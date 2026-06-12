# Research: sources/linux/arch/m68k/include/uapi/asm/bootinfo-virt.h

## Purpose
Defines boot information ABI or handling.

## Important APIs/Data Structures
- Constants/macros: `_UAPI_ASM_M68K_BOOTINFO_VIRT_H`, `BI_VIRT_QEMU_VERSION`, `BI_VIRT_GF_PIC_BASE`, `BI_VIRT_GF_RTC_BASE`, `BI_VIRT_GF_TTY_BASE`, `BI_VIRT_VIRTIO_BASE`, `BI_VIRT_CTRL_BASE`, `VIRT_BOOTI_VERSION`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Dependencies are mostly implicit via the build system and compile-time configuration symbols visible in the surrounding arch tree.

## Integration Points
This file integrates with the userspace ABI: libc, tooling, and kernel/userspace interfaces consume these constants or structs directly.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
