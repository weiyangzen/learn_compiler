# Research: sources/linux/arch/arm64/lib/strlen.S

## Purpose
This file implements an optimized ARM64 `strlen` using parallel zero-byte detection and page-crossing-aware loads.

## Important APIs/Data Structures
The exported API is `strlen`, via `__pi_strlen`. Important constants include the repeated-byte masks used for zero detection, and the file also includes `asm/mte-def.h`, indicating awareness of tagged-address constraints.

## Control Flow
The routine aligns toward wider loads, uses paired 16-byte reads in a main loop, and tests for embedded NULs with subtract/or/bic syndrome logic. A dedicated page-cross path masks bytes before the true string start so that speculative aligned loads do not mis-handle early bytes around a page boundary.

## Dependencies
It depends on assembler support and MTE definition helpers. Build selection comes from [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This is a core string primitive exported by the architecture library. Its design parallels `strnlen` and the string-compare routines in the same directory.

## Risks
Page-crossing and endian masking are the delicate parts; a mistake there would either fault or miscount on strings near a page end. Tagged pointer handling is also implicitly sensitive because ARM64 users increasingly combine string code with MTE-tagged addresses.

## Test/Build Signals
Signals are correct lengths for empty strings, long strings, and strings whose terminator sits near an alignment or page boundary.
