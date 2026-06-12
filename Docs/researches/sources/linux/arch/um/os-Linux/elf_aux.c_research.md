# Research: sources/linux/arch/um/os-Linux/elf_aux.c

## Purpose
- Scans the host ELF auxiliary vector to capture platform and HWCAP data for UML runtime setup.

## Important APIs/Data Structures
- Notable file-scope state: `char * elf_aux_platform;`, `long elf_aux_hwcap;`.

## Control Flow
- `scan_elf_aux()` walks the host-provided auxiliary vector at the end of `envp`, records selected entries, and leaves global platform/HWCAP values for later startup consumers.

## Dependencies
- Direct includes reference: `<elf.h>`, `<stddef.h>`, `<init.h>`, `<elf_user.h>`, `<mem_user.h>`, `"internal.h"`, `<linux/swab.h>`.
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- The code is infrastructure-heavy and sits on subsystem boundaries, so failures often surface as indirect boot, build, or teardown problems.

## Test/Build Signals
- The file is 50 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
