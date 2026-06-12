# Research: sources/linux/scripts/extract-sys-certs.pl

## Purpose
`extract-sys-certs.pl` extracts the built-in system certificate list from `vmlinux` and writes it to a keyring file. It can use `System.map` as a fallback when the input image lacks a usable symbol table.

## Important APIs/data structures
- Parsed section records store `name`, `vma`, `len`, and file offset `foff`.
- `%symbols` maps symbol names to addresses from `nm` or optional System.map.
- Required symbols are `__cert_list_start` and `system_certificate_list_size`.

## Control flow
The script parses `objdump -h` section headers, parses symbols from `nm`, optionally falls back to `-s <systemmap-file>`, locates the section containing the certificate start and size symbol, reads the size from vmlinux, bounds-checks the range, reads the certificate bytes, and writes them to the output keyring file.

## Dependencies
It depends on Perl, `Math::BigInt`, `Fcntl`, external `objdump`, and `nm`. It requires symbols or a matching System.map.

## Integration points
It is a build/debug helper for extracting kernel builtin trusted certificates from vmlinux-like images.

## Risks
It relies on textual `objdump`/`nm` formats. It assumes the size symbol is in the same section as the certificate list. Endianness/native unpack of `system_certificate_list_size` uses Perl `L!`, so host/kernel assumptions matter.

## Test/build signals
Signals include successful symbol discovery, certificate object contained in one section, exact byte count written, and useful fallback behavior when `nm` yields no symbols but System.map is provided.
