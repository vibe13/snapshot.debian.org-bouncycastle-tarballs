# BouncyCastle legacy source archive

A source store for **BouncyCastle versions that are no longer obtainable from upstream** — the
old releases whose master "crypto" source distribution has been removed from bouncycastle.org
and that predate the `bcgit/bc-java` git-tag era (tags start at `r1rv49`, i.e. 1.49). This repo
preserves those source trees so they are not lost.

Versions that still have an upstream git tag (1.49+) do **not** belong here — this archive is
only for sources that would otherwise be unavailable. 
Versions which still have an upstream git tag should nbe hosted in [lightwell/lightwell-builds/github.com-bcgit-bc-java](https://gitlab.cee.redhat.com/lightwell/lightwell-builds/github.com-bcgit-bc-java).

## Layout

- **`main`** — the tarball archive + this index. The original source tarballs live under
  [`tarballs/`](tarballs/), stored exactly as obtained (never repacked). Each is catalogued
  below with its provenance and checksum so its integrity is verifiable.
- **per-version branches** — one **orphan** branch per version, holding the *extracted,
  pristine* upstream tree at the repo root. Orphan because these versions share no history or
  directory layout with each other. Each branch carries an immutable tag pinning that version.

Only upstream source is kept, unmodified — nothing is added on top.

## Catalog

| Version | Tarball (`tarballs/` on `main`) | Source | sha1 | Size | Branch / tag |
|---|---|---|---|---|---|
| **1.46** | `bouncycastle_1.46+dfsg.orig.tar.gz` | [Debian snapshot](https://snapshot.debian.org/file/491b01a47d23825845144bf89ef9aff0bd0e5a95) | `491b01a47d23825845144bf89ef9aff0bd0e5a95` | 6,148,608 B | `legacy/1.46` / `bc-1.46-base` |

> The 1.46 tarball is Debian's `+dfsg` repack of the upstream master distribution — the
> `crypto-146` source is gone from bouncycastle.org and there is no git tag for it. `+dfsg`
> only strips the prebuilt `lib/*.jar`; the full source tree is intact.

## Verifying a tarball

```bash
sha1sum tarballs/bouncycastle_1.46+dfsg.orig.tar.gz
# → 491b01a47d23825845144bf89ef9aff0bd0e5a95
```

## Adding a version

1. Obtain the pristine upstream source tarball; **do not repack it**.
2. On `main`: drop it under `tarballs/` and add a Catalog row (filename, source URL, sha1,
   size, intended branch + tag).
3. Create the orphan branch and extract the tarball into it:
   ```bash
   git checkout --orphan legacy/<ver>
   git rm -rf .
   tar -xf /path/to/<tarball> --strip-components=1   # land the tree at the repo root
   git add -A && git commit -m "BouncyCastle <ver> upstream source (<tarball>, sha1 <hash>)"
   git tag bc-<ver>-base
   git push origin legacy/<ver> --tags
   ```

Keep version branches pristine: upstream source only, no modifications.
