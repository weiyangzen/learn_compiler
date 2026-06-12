# Research: sources/linux/tools/firmware/ihex2fw.c

## Purpose

`ihex2fw.c` converts Intel HEX text files into the compact binary firmware record format used by the Linux kernel.

## Important APIs and Data Structures

- `struct ihex_binrec` is the output record: linked-list pointer for the tool, 32-bit address, 16-bit length, and flexible data payload.
- Options: `-w` parses wide 16-bit record lengths, `-s` sorts output records by address, and `-j` includes start-address records.
- `nybble()` and `hex()` parse ASCII hex while accumulating the Intel HEX checksum.
- `process_ihex()`, `file_record()`, and `output_records()` implement parse, ordering, and binary serialization.

## Control Flow

`main()` parses options, opens or maps the source, opens the destination, calls `process_ihex()`, then writes records. The parser scans for `:`, decodes length/address/type/data/checksum, validates checksum, tracks extended segment or linear address offsets, files data records, optionally files start address records, and stops on EOF. Output converts address and length to network byte order, writes 4-byte-aligned records, and appends a six-byte zero EOF record.

## Dependencies

The utility uses POSIX file APIs, `mmap()`, `write()`, byte-order helpers from `<arpa/inet.h>`, and libc allocation/string functions.

## Integration Points

It is built by `tools/firmware/Makefile` and produces firmware blobs compatible with kernel-side ihex firmware loading expectations. It accepts stdin/stdout when either path is `-`.

## Risks

The parser treats invalid hex characters as zero because `nybble()` does not report errors. Some allocated records are not freed on parse errors, acceptable for a short-lived tool but still a leak. Wide-record and jump-record behavior must match consumers of the binary format. Address sorting only occurs when `-s` is set.

## Test and Build Signals

Build success requires standard POSIX headers. Functional signals include successful conversion of data, EOF, extended address, and start address records; checksum failures should print the input line; malformed EOF or unknown record types should return an error.
