# Research: sources/linux/include/linux/mtd/xip.h

## Purpose
This header defines architecture hooks and annotation support for execute-in-place MTD flash operations. It exists so flash state-changing routines can run safely while code may otherwise execute from the same flash device.

## Important APIs/Data Structures
- `__xipram` marks routines that must be relocated to RAM when `CONFIG_XIP_KERNEL` is enabled.
- Architecture macros expected from `asm/mtd-xip.h` include `xip_irqpending()`, `xip_currtime()`, `xip_elapsed_since(x)`, and `xip_iprefetch()`.
- Optional `xip_cpu_idle()` lets an architecture enter an idle state during longer flash delays.

## Control Flow
When `CONFIG_MTD_XIP` is enabled, the header includes compiler support and architecture primitives. If the architecture does not provide IRQ/timer primitives, warning directives fire and fallback macros return zero, meaning XIP-aware wait handling is effectively disabled. Outside XIP configurations, `__xipram` is defined away.

## Dependencies
The active XIP path depends on `linux/compiler.h` and an architecture-specific `asm/mtd-xip.h`. The header is otherwise dependency-light and designed to compile into no-op definitions when XIP support is disabled.

## Integration Points
MTD flash drivers can annotate critical functions with `__xipram` and use the `xip_*` hooks while writing or erasing flash. Architecture code supplies the hardware-specific interrupt, timer, prefetch, and idle behavior.

## Risks
If required architecture primitives are missing, writes and erases can make the system unresponsive because interrupt-aware wait handling is disabled. Any function that changes flash away from array mode must not execute from flash, so missing `__xipram` annotation is a boot/runtime hazard on XIP kernels.

## Test/Build Signals
Build-time warnings identify missing architecture support. Runtime validation should exercise MTD writes/erases on XIP systems while interrupts remain responsive, and should verify that annotated routines are placed in the expected RAM/executable section.
