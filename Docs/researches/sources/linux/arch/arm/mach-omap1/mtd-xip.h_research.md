# Research: sources/linux/arch/arm/mach-omap1/mtd-xip.h

## Purpose
Architecture-specific support glue for executing in place (XIP) from MTD flash on OMAP1. It provides timer access, IRQ-pending detection, elapsed-time approximation, and an idle primitive that do not depend on the full kernel services.

## Important APIs/Data Structures
- `xip_omap_mpu_timer_regs_t`: raw timer register layout.
- `xip_omap_mpu_timer_base(n)` and `xip_omap_mpu_timer_read()`.
- Macros `xip_irqpending()`, `xip_currtime()`, `xip_elapsed_since(x)`, and `xip_cpu_idle()`.

## Control Flow
- Pure inline/macro logic: time is read from the MPU timer, pending interrupts from interrupt-controller registers, and idle uses a direct ARM coprocessor instruction.

## Dependencies
- Depends on `hardware.h` and OMAP1 I/O translation.
- Included indirectly from the generic MTD XIP support rather than directly by drivers.

## Integration Points
- Gives the generic XIP code enough OMAP1-specific primitives to wait for delays and react to interrupts while code is executing from flash.

## Risks
- Uses hard-coded timer scaling (`/ 6`) as an approximation, which is acceptable per the comment but not exact.
- Direct assembly idle and raw register access bypass higher-level kernel abstractions entirely.

## Test/Build Signals
- Build signal is successful inclusion from the MTD XIP path.
- Runtime validation would be stable XIP timing/interrupt behavior on systems that actually boot or execute from flash.
