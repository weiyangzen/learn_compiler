# Research: sources/linux/scripts/extract-vmlinux

## Purpose
`extract-vmlinux` extracts an uncompressed `vmlinux` ELF image from a compressed or bootable kernel image. It scans for known compression signatures, attempts decompression, and validates candidates with `file` or `readelf`.

## Important APIs/data structures
- `check_vmlinux()` validates a candidate and writes it to stdout on success.
- `try_decompress()` scans for a header pattern, decompresses from each offset to a temp file, then checks it.
- Supported formats include gzip, xz, bzip2, lzma, lzop, lz4, and zstd.

## Control flow
After argument validation and temp setup, the script tries each decompressor signature. If all fail, it checks the original image as already-uncompressed. On success it streams the extracted image to stdout and logs the method/offset to stderr; on failure it reports that vmlinux cannot be found.

## Dependencies
It depends on POSIX shell utilities, `mktemp`, `tr`, `grep -abo`, `tail`, `file`, `readelf`, and optional decompressor commands.

## Integration points
It is used by debugging and symbol workflows that need the ELF image hidden inside architecture-specific kernel packaging.

## Risks
False-positive magic bytes are possible but filtered by ELF validation. Missing decompressor programs reduce coverage. The script writes binary output to stdout, so caller redirection matters.

## Test/build signals
Signals include extraction from representative compressed formats, stderr method reporting, valid `readelf -h` on output, and no temp-file leakage.
