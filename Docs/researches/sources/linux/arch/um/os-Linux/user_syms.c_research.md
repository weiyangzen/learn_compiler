# Research: sources/linux/arch/um/os-Linux/user_syms.c

## Purpose
- Exports selected string and fortified helper symbols so UML user-side objects can link as kernel modules.

## Important APIs/Data Structures
- Relevant macros or build constants: `__NO_FORTIFY`.
- Exported symbols/hooks: `EXPORT_SYMBOL(strstr);`, `EXPORT_SYMBOL(memcpy);`, `EXPORT_SYMBOL(memmove);`, `EXPORT_SYMBOL(memset);`, ....

## Control Flow
- The file is declarative: it conditionally exports compiler-emitted string and fortify helpers so loadable modules can resolve them on UML builds.

## Dependencies
- Direct includes reference: `<linux/types.h>`, `<linux/module.h>`.
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- The code is infrastructure-heavy and sits on subsystem boundaries, so failures often surface as indirect boot, build, or teardown problems.

## Test/Build Signals
- The file is 37 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
