# Research: sources/linux/arch/arm/kernel/v7m.c

## Purpose
- Provides the ARMv7-M restart hook by issuing a system reset request through the SCB AIRCR register.

## Important APIs/Data Structures
- Key C entry points include armv7m_restart.

## Control Flow
- Control flow is file-local and centers on the exported helper functions declared above.

## Dependencies
- Direct dependencies include linux/io.h, linux/reboot.h, asm/barrier.h, asm/v7m.h.

## Integration Points
- Acts as the architecture restart primitive for Cortex-M style ARM builds that wire reboot through `armv7m_restart()`.

## Risks
- The main risk is architecture-specific behavior that is only exercised on the matching ARM core or board family.

## Test/Build Signals
- Primary signals are successful compilation of this object and any exported symbols, initcalls, or descriptor registrations it contributes.
