# Research: sources/linux/lib/raid6/mktables.c

## Purpose

Host build utility that generates RAID6 Galois-field lookup tables used by syndrome and recovery code.

## Important APIs and Data Structures

- Defines helper functions `gfmul()` and `gfpow()`.
- Prints `raid6_gfmul`, `raid6_vgfmul`, `raid6_gfexp`, `raid6_gflog`, `raid6_gfinv`, and `raid6_gfexi` C definitions.

## Control Flow

- `main()` computes GF(2^8) multiplication under polynomial 0x1d, derives exponent/log/inverse tables, prints aligned arrays, and emits kernel export directives when compiled into generated `tables.c`.
- The Makefile redirects stdout into the generated source file.

## Dependencies

- Depends on host C library headers and the generated output including `<linux/raid/pq.h>`.
- Run by `lib/raid6/Makefile` as a host program.

## Integration Points

- Generated tables are consumed by generic recovery, SIMD recovery shuffle tables, and algorithm selection test data.
- The vector table layout supports nibble-based SIMD multiplication.

## Risks

- A table-generation bug would corrupt every RAID6 recovery backend.
- Host-tool output formatting is part of the kernel build contract.

## Test and Build Signals

- Build signal is successful `mktables` execution and generated `tables.c` compilation.
- Runtime signal is RAID6 generation/recovery tests matching known GF arithmetic.
