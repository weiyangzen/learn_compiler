# Research: sources/linux/arch/m68k/include/uapi/asm/bootinfo-vme.h

## Purpose
Defines boot information ABI or handling.

## Important APIs/Data Structures
- Constants/macros: `_UAPI_ASM_M68K_BOOTINFO_VME_H`, `BI_VME_TYPE`, `BI_VME_BRDINFO`, `VME_TYPE_TP34V`, `VME_TYPE_MVME147`, `VME_TYPE_MVME162`, `VME_TYPE_MVME166`, `VME_TYPE_MVME167`, `VME_TYPE_MVME172`, `VME_TYPE_MVME177`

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
