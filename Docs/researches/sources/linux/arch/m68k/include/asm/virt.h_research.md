# Research: sources/linux/arch/m68k/include/asm/virt.h

## Purpose
Declares virtual platform or address translation helpers.

## Important APIs/Data Structures
- Types: `struct virt_booter_device_data`, `struct virt_booter_data`
- Call surface: `virt_init_IRQ`, `virt_bi_data`
- Constants/macros: `__ASM_VIRT_H`, `NUM_VIRT_SOURCES`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `virt_init_IRQ`.

## Dependencies
- External linkage points referenced or exported here include `virt_bi_data`, `virt_init_IRQ`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
