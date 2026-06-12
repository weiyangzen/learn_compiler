# Research: sources/linux/arch/m68k/include/uapi/asm/bootinfo.h

## Purpose
Defines the bootloader-to-kernel bootinfo record ABI for m68k, including generic record layouts, machine identifiers, CPU/FPU/MMU bitmasks, and boot interface versioning.

## Important APIs/Data Structures
- Types: `struct bi_record`, `struct mem_info`, `struct bootversion`
- Constants/macros: `_UAPI_ASM_M68K_BOOTINFO_H`, `BI_LAST`, `BI_MACHTYPE`, `BI_CPUTYPE`, `BI_FPUTYPE`, `BI_MMUTYPE`, `BI_MEMCHUNK`, `BI_RAMDISK`, `BI_COMMAND_LINE`, `BI_RNG_SEED`

## Control Flow
The header first pulls in `linux/types.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `linux/types.h`

## Integration Points
This file integrates with the userspace ABI: libc, tooling, and kernel/userspace interfaces consume these constants or structs directly.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
