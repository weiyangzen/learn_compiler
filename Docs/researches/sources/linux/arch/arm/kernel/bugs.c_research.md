# Research: sources/linux/arch/arm/kernel/bugs.c

## Purpose
Runs final architecture bug checks during CPU initialization, mainly around write-buffer issues and optional per-CPU bug hooks.

## Important APIs/Data Structures
Exports `check_other_bugs()` and `arch_cpu_finalize_init()`. Uses external low-level hooks `cpu_check_bugs()` and `check_writebuffer_bugs()`.

## Control Flow
`arch_cpu_finalize_init()` is the only real path: it first invokes write-buffer validation, then calls `check_other_bugs()`, which conditionally dispatches to `cpu_check_bugs()` when `MULTI_CPU` support and the callback are present.

## Dependencies
Depends on `asm/bugs.h` and `asm/proc-fns.h` for architecture-specific bug hook declarations.

## Integration Points
Part of ARM CPU bring-up sequencing. It lets processor-specific code append late errata handling without embedding those checks in common setup code.

## Risks
The file is tiny, but omission or misordering here can leave errata undetected. Because the hooks are indirect, failures may be silent unless downstream code exposes them.

## Test/Build Signals
Main signal is successful boot on affected CPUs. Any warning or panic from the invoked bug-check helpers would surface at early init time.
