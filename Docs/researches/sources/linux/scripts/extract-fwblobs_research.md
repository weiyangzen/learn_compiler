# Research: sources/linux/scripts/extract-fwblobs

## Purpose
`extract-fwblobs` extracts built-in firmware blobs from a non-stripped `vmlinux`. It finds firmware symbol ranges and copies each binary blob from the file into the current directory using the firmware name.

## Important APIs/data structures
- `RD_ADDR_HEX` and `RD_OFF_HEX` are the virtual address and file offset of `.rodata`.
- `FW_SYMS` is generated from `readelf -sW`, pairing previous symbol names with `fw_end` addresses.
- Per-entry fields are firmware name, start address, and end address.

## Control flow
The script requires one vmlinux argument. It extracts `.rodata` address/offset from `readelf -SW`, builds firmware symbol entries from `readelf -sW`, strips `_fw_` and `_bin` from names, computes file offset and size, and uses `dd` with byte skipping to write each firmware file.

## Dependencies
It depends on Bash, `readelf`, `grep`, `awk`, `printf`, and `dd`. It requires a non-stripped image with expected built-in firmware symbols.

## Integration points
The script is a debugging/extraction helper for kernels built with firmware blobs linked into `vmlinux`. It consumes standard ELF metadata and outputs firmware files in the working directory.

## Risks
Symbol pairing depends on sorted `readelf` output and naming conventions. It does not validate write collisions or malformed sizes. Stripped images or changed symbol naming make extraction impossible.

## Test/build signals
Expected signals are non-empty `FW_SYMS`, correct computed offsets inside `.rodata`, and output files whose sizes equal symbol range lengths.
