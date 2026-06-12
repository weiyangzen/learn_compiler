# Research: sources/linux/arch/m68k/kernel/sun3-head.S

## Purpose
This file is the specialized early boot assembly for Sun-3 systems, separate from the generic MMU-enabled `head.S` path.

## Important APIs/data structures
Important entry points are `_stext` and `_start`. The file reserves early paging tables (`swapper_pg_dir`, `pg0`, `kernel_pmd_table`) and globals such as `kpt` and `availmem`.

## Control flow
The code raises interrupt priority, sets function codes, enters context zero, mirrors the bootloader’s existing segment mappings into high virtual memory, disables caches, jumps into high memory, sets up the initial task stack, deliberately poisons MSP to catch misuse, then calls `sun3_init()`, `base_trap_init()`, and finally `start_kernel()`.

## Dependencies
It depends on Sun-3 control register definitions and page constants from `asm/contregs.h`, `asm/sun3-head.h`, and generic entry/page headers.

## Integration points
`vectors.c` provides `base_trap_init()`, while Sun-3-specific setup code handles `sun3_init()`. The linker and later memory-management code rely on the early tables reserved here.

## Risks
This path assumes a distinct Sun-3 MMU/segment environment and manually copies the bootloader’s mappings. Errors in segment-map mirroring or cache setup would fail before standard diagnostics exist.

## Test/build signals
Successful boot on Sun-3 hardware is the primary validation. Build-time signal is clean assembly against Sun-3-only headers and symbols.
