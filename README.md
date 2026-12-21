# SnapDiff

Create deterministic directory snapshots and compare them later. SnapDiff stores relative paths, file sizes and a stable FNV-1a content fingerprint in a plain text manifest. It is intended for change detection, not cryptographic integrity.

## Usage
```sh
snapdiff snapshot ./project snapshot.sdf
snapdiff compare snapshot.sdf ./project
```
The manifest is written outside the scanned tree when possible. Symlinks are skipped; .git and target directories are excluded.
