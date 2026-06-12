# Research: sources/linux/arch/x86/hyperv/mshv-asm-offsets.c

## Purpose
This file generates assembly-visible offset definitions for the `mshv_vtl_cpu_context` structure used by the Hyper-V VTL assembly return path.

## Important APIs/Data Structures
- The single `common()` function emits `OFFSET()` records for register and `cr2` fields in `mshv_vtl_cpu_context`.
- The output is only generated when `CONFIG_HYPERV_VTL_MODE` is enabled.

## Control Flow
- Kbuild compiles this file with `COMPILE_OFFSETS` defined, producing assembly output that is post-processed into `mshv-asm-offsets.h`.

## Dependencies
- Uses `<linux/kbuild.h>` offset-generation macros and the Hyper-V structure definition from `<asm/mshyperv.h>`.

## Integration Points
- The generated header is consumed by `mshv_vtl_asm.S`.
- The Makefile establishes the build dependency chain.

## Risks
- Structure layout drift without regenerating or consuming matching offsets would break the VTL return assembly.

## Test/Build Signals
- Successful generation of `mshv-asm-offsets.h` is the main build signal.
- Runtime correctness surfaces indirectly through `mshv_vtl_return_call()` saving and restoring the right registers.
