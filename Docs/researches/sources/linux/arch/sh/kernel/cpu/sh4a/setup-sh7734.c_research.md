# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7734.c

## Purpose
Defines SH7734 platform setup for serial, RTC, I2C, and TMU devices, and provides a more modern interrupt layout with both SoC interrupt sources and selectable external IRQ/IRL pin modes.

## Important APIs/Data Structures
- Device descriptors cover `scif0-5`, RTC, `i2c0`, and `tmu0-2`, with `sh7734_devices[]` and `sh7734_early_devices[]` publishing nearly the same set.
- `vectors[]`, `groups[]`, `mask_registers[]`, and `prio_registers[]` define the main SoC interrupt controller.
- `irq3210_*` tables and `intc_desc_irq3210` describe external pins in IRQ mode.
- `vectors_irl3210[]` and `intc_desc_irl3210` cover IRL mode.

## Control Flow
`plat_early_device_setup()` publishes the early platform devices. `plat_irq_setup()` first masks external interrupt lines, selects IRL mode for IRL3-0, disables the holding function to stay in SH-4 mode, and registers the main `intc_desc`. If board code later calls `plat_irq_setup_pins(mode)`, the function switches hardware mode bits and optionally registers the external IRQ or IRL descriptor that matches the requested wiring mode.

## Dependencies
Uses platform-device support, SH serial/timer infrastructure, and the SH interrupt-controller framework. The external-pin mode handling depends on `IRQ_MODE_*` constants from `<asm/irq.h>`.

## Integration Points
Integrates with `sh-sci`, `sh-rtc`, `i2c-sh7734`, `sh-tmu`, and the INTC framework. Board-specific external interrupt wiring is the key integration point: the same SoC image can be configured for IRQ or IRL behavior at runtime.

## Risks
`scif5_resources` reuses the same MMIO base as `scif3`, so this platform map deserves scrutiny from anyone changing serial support. External-pin setup writes controller mode bits directly, so choosing the wrong `IRQ_MODE_*` can leave the board without working external interrupts.

## Test/Build Signals
Build signal is successful SH7734 platform compilation. Runtime signals are correct early serial/timer operation, successful RTC/I2C probe, and verified external interrupt behavior in whichever `plat_irq_setup_pins()` mode the board selects.
