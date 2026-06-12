# Research: sources/linux/drivers/irqchip/irq-vic.c

## Purpose
This file implements ARM PL190/PL192/Versatile Vectored Interrupt Controller support, including root and cascaded operation, valid source masking, wake-source tracking, and suspend/resume restore.

## Important APIs/Data Structures
`struct vic_device` stores each VIC base, base IRQ, valid/resume masks, saved PM registers, and domain. Static `vic_devices` supports early registration. `vic_chip` provides ack, mask, unmask, and optional wake callbacks. `vic_irqdomain_ops` maps valid hwirqs to level handlers.

## Control Flow
OF init maps registers, reads `valid-mask` and `valid-wakeup-mask`, maps an optional parent IRQ, and calls `__vic_init()`. Initialization identifies the AMBA vendor, handles ST's modified 64-interrupt variant specially, disables and clears interrupts, initializes vector registers, registers the VIC, and creates mappings. Root handling iterates all registered VICs until no pending IRQ remains; cascaded handling dispatches pending bits for one VIC.

## Dependencies
The driver depends on ARM exception IRQ handling, OF address/IRQ helpers, irqdomain simple domains, chained IRQ handling, AMBA vendor IDs, and syscore PM.

## Integration Points
Compatible strings are `arm,pl190-vic`, `arm,pl192-vic`, and `arm,versatile-vic`. The exported `vic_init()` allows non-DT registration. PM hooks are registered by `late_initcall()` if VICs exist.

## Risks
The static array size is controlled by `CONFIG_ARM_VIC_NR`. Invalid sources are rejected during mapping. Wake enable is limited to `resume_sources`. Vendor-specific ST behavior uses base-address offset detection, which is delicate.

## Test/Build Signals
Build signals include early `IRQCHIP_DECLARE`, exported `vic_init()`, and PM late init. Runtime validation includes root/cascaded modes, valid mask filtering, wake resume, and ST modified-cell initialization.
