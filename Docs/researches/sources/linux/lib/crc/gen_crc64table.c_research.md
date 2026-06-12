# Research: sources/linux/lib/crc/gen_crc64table.c

## Purpose
Host build tool that generates `crc64table.h` for generic CRC64 ECMA and CRC64-NVME implementations.

## Important APIs/Data Structures
Defines polynomial constants `CRC64_ECMA182_POLY` and `CRC64_NVME_POLY`, host arrays `crc64_table` and `crc64_nvme_table`, helpers to generate reflected and non-reflected tables, `output_table()`, `print_crc64_tables()`, and `main()`.

## Control Flow
At build time, it computes the ECMA MSB-first table and NVME reflected table, then prints kernel C definitions for cacheline-aligned `u64` arrays.

## Dependencies
Depends on host libc headers, Kbuild hostprogs, and table declarations expected by `crc64-main.c`.

## Integration Points
The Makefile runs this program to create `$(obj)/crc64table.h` before compiling `crc64-main.o`.

## Risks
The ECMA and NVME variants use opposite bit orders; mixing the generator routines or polynomial constants would produce hard-to-detect CRC mismatches. Output formatting must remain valid kernel C.

## Test/Build Signals
Signals include generated `crc64table.h`, successful `crc64-main.o` compilation, and CRC64 KUnit tests validating both generated tables.
