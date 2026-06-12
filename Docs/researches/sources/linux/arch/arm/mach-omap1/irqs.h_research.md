# Research: sources/linux/arch/arm/mach-omap1/irqs.h

## Purpose
Central interrupt-number definition header for OMAP1. It assigns symbolic IRQ numbers for base controller interrupts, second-level handler interrupts, GPIO and MPUIO ranges, and optional FIQ space.

## Important APIs/Data Structures
- Symbolic IRQ macros such as `INT_KEYBOARD`, `INT_I2C`, `INT_MMC`, `INT_RTC_ALARM`, `INT_1610_MMC2`, and `INT_7XX_USB_OTG`.
- Range helpers `IH2_BASE`, `IH_GPIO_BASE`, `IH_MPUIO_BASE`, and `OMAP_IRQ_END`.
- `OMAP_IRQ_BIT(irq)` and optional `FIQ_START`.

## Control Flow
- No executable logic; this is a numbering contract shared across board files and core subsystems.

## Dependencies
- Depends on `NR_IRQS_LEGACY` from the ARM IRQ layer.
- Used throughout this subset by board files, IRQ setup, GPIO registration, DMA setup, framebuffer, and device registration.

## Integration Points
- Gives all OMAP1 support code a consistent symbolic vocabulary for interrupts before Linux IRQ descriptors are allocated.

## Risks
- Since many subsystems consume these macros, an incorrect value would propagate broadly.
- The header mixes family-specific and common interrupts; consumers must use the right subset for the current CPU family.

## Test/Build Signals
- Build signal is successful use of symbolic IRQs across the OMAP1 sources.
- Runtime validation is indirect through correct IRQ routing, especially for cascaded controllers and per-family peripherals.
