# Research: sources/linux/arch/mips/tools/loongson3-llsc-check.c

## Purpose
Implements a host-side static checker that scans MIPS machine code for unsafe Loongson 3 LL/SC sequences and branch/sync hazards.

## Important APIs/Data Structures
- function `usage()` calling `fprintf`
- function `se16()`
- function `is_ll()`
- function `is_sc()`
- function `is_sync()`
- function `is_branch()` calling `se16`
- function `check_ll()` calling `is_sync, le32toh, fprintf`
- function `check_code()` calling `fprintf, is_ll, le32toh`
- macro `OP_SPECIAL`
- macro `OP_REGIMM`

## Control Flow
- Top-level execution visible in this file follows the function order: `usage()` -> `fprintf`; `se16()`; `is_ll()`; `is_sc()`; `is_sync()`; `is_branch()` -> `se16`; `check_ll()` -> `is_sync, le32toh, fprintf, is_sc`.

## Dependencies
- Included headers: `byteswap.h`, `elf.h`, `endian.h`, `errno.h`, `fcntl.h`, `inttypes.h`, `stdbool.h`, `stdio.h`, `stdlib.h`, `string.h`.

## Integration Points
- This file integrates by being compiled into the active architecture image and referenced by neighboring platform code.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- For host tools, successful compilation and correct processing of representative ELF inputs are the relevant build signals.
