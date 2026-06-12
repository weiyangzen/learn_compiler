# Research: sources/linux/arch/x86/platform/uv/Makefile

## Purpose
This Makefile selects SGI/HPE UV platform support objects for x86.

## Important APIs/Data Structures
- `obj-$(CONFIG_X86_UV) += bios_uv.o uv_irq.o uv_time.o uv_nmi.o` builds BIOS interface, IRQ routing, RTC timekeeping, and NMI handling together.

## Control Flow
- Kbuild links all four UV support objects when `CONFIG_X86_UV` is enabled.

## Dependencies
- Depends on UV platform configuration and the associated x86/UV infrastructure.

## Integration Points
- Build-time collector for the UV platform runtime components.

## Risks
- The file intentionally groups tightly coupled runtime pieces; partial inclusion is not supported.

## Test/Build Signals
- Build inclusion under `CONFIG_X86_UV` is the main signal.
