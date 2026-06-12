# Research: sources/linux/scripts/extract-ikconfig

## Purpose
`extract-ikconfig` extracts an embedded kernel `.config` from a kernel image when the kernel was built with `CONFIG_IKCONFIG`. It supports direct and compressed images by scanning for known compression headers and the `IKCFG_ST` gzip marker.

## Important APIs/data structures
- `cf1` is the `IKCFG_ST` plus gzip magic pattern.
- `dump_config()` locates and zcats the embedded config stream.
- `try_decompress()` scans for a compression header, decompresses to a temp file, then calls `dump_config()`.

## Control flow
The script validates a single non-empty image argument, creates temp files with cleanup trap, first tries `dump_config()` on the raw image, then tries gzip, xz, bzip2, lzma, lzop, lz4, and zstd decompression paths. It prints the config and exits on success, otherwise emits an error.

## Dependencies
It depends on POSIX shell utilities plus `tr`, `grep -abo`, `tail`, `zcat`, and optional decompressor commands (`gunzip`, `unxz`, `bunzip2`, `unlzma`, `lzop`, `lz4`, `unzstd`).

## Integration points
This is a standalone support script analogous to reading `/proc/config.gz` from a running system. It is useful for build/debug workflows that only have a kernel image.

## Risks
Header scanning can find false positives, though `dump_config()` validates by attempting zcat. Temporary filenames use the process ID under `/tmp`, so modern `mktemp` would be safer. Missing decompressor tools silently reduce supported formats.

## Test/build signals
Signals include successful extraction from uncompressed and compressed kernel fixtures, cleanup of temp files, and correct failure status/message when no embedded config exists.
