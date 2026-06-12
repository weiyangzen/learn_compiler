# Research: sources/linux/lib/crc/gen_crc32table.c

## Purpose
Host build tool that generates `crc32table.h` for the generic CRC32 implementation.

## Important APIs/Data Structures
Defines host arrays `crc32table_le`, `crc32table_be`, and `crc32ctable_le`; helpers `crc32init_le_generic()`, `crc32init_le()`, `crc32cinit_le()`, `crc32init_be()`, `output_table()`, and `main()`.

## Control Flow
At build time, `main()` initializes the three 256-entry tables from kernel CRC32 polynomial constants, prints a generated-file banner, and emits C definitions for cacheline-aligned lookup tables consumed by `crc32-main.c`.

## Dependencies
Depends on host libc headers, `include/linux/crc32poly.h`, generated autoconf, and Kbuild hostprogs support.

## Integration Points
The Makefile builds and runs this program to produce `$(obj)/crc32table.h` before compiling `crc32-main.o`.

## Risks
The generator is build-host code, not kernel runtime code. It must stay deterministic and produce declarations compatible with kernel C. Polynomial constants must match the APIs' reflected and non-reflected conventions.

## Test/Build Signals
Signals include `GEN crc32table.h` in builds, table header content changing only when generator or polynomial constants change, and CRC32 KUnit tests validating generated tables indirectly.
