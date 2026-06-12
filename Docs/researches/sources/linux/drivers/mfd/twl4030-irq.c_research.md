# Research: sources/linux/drivers/mfd/twl4030-irq.c

## Purpose
This file implements TWL4030/TWL5031 interrupt demultiplexing. It handles the two-stage PIH/SIH hardware model, creates Linux nested IRQs, configures SIH masks and edge detection, and exposes setup functions for the TWL core and child modules.

## Important APIs/Data Structures
`struct sih` describes a secondary interrupt handler block: module ID, control register, ISR/IMR offsets, EDR offsets, bit count, and interrupt-line support. `sih_modules_twl4030[]` and `sih_modules_twl5031[]` describe chip-specific PIH bit order. `struct sih_agent` holds per-SIH IRQ base, mask state, pending edge changes, lock, and IRQ name.

## Control Flow
`twl4030_init_chip_irq()` selects the SIH table by chip name. `twl4030_init_irq()` allocates descriptors for PIH plus power IRQs, masks/clears SIH modules, installs simple handlers for PIH children, sets up the power SIH, and requests the parent threaded IRQ. The parent handler reads PIH ISR and dispatches nested PIH IRQs. `twl4030_sih_setup()` creates nested IRQs for a specific SIH module and replaces the corresponding PIH IRQ with a threaded SIH handler. The SIH handler reads/acks ISR and dispatches leaf IRQs.

## Dependencies
The file depends on TWL core exported `twl_i2c_*` helpers, IRQ domains/descriptors, threaded IRQs, nested IRQ APIs, and local `twl-core.h`.

## Integration Points
`twl-core.c` calls chip selection and core IRQ initialization. Child drivers can call `twl4030_sih_setup()` for supported SIH modules. Linux IRQ consumers receive nested IRQ numbers allocated from the TWL IRQ base.

## Risks
Cleanup is explicitly incomplete: `twl4030_exit_irq()` only logs that it cannot clean up. IRQ mask/type operations defer I2C writes until bus unlock and depend on shared EDR registers. USB and some accessory blocks do not use standard SIH organization and are skipped or limited. Error recovery on ISR read failure is minimal.

## Test/Build Signals
Runtime signals include probe logs for PIH and SIH IRQ ranges, successful PWR_INT dispatch, child SIH setup logs, edge-trigger configuration writes, and nested IRQ delivery for power/GPIO/keypad-type events.
