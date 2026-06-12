# Research: sources/linux/drivers/mfd/max8997-irq.c

## Purpose
This file implements interrupt controller support for the Maxim MAX8997/MAX8966 MFD. It maps PMIC, MUIC, GPIO, flash, and placeholder fuel-gauge interrupt sources into Linux nested IRQs.

## Important APIs and Data Structures
`max8997_mask_reg[]` maps logical interrupt groups to their hardware mask registers. `struct max8997_irq_data` maps each logical IRQ to a group and bit mask, populated by `max8997_irqs[]`. `get_i2c()` chooses the proper I2C client for PMIC or MUIC-backed groups. Public APIs are `max8997_irq_init()` and `max8997_irq_resume()`. `max8997_irq_chip` provides mask/unmask hooks and deferred hardware writes through `max8997_irq_sync_unlock()`.

## Control Flow
`max8997_irq_init()` initializes mask state to all masked, writes mask registers, snapshots GPIO state, creates a linear IRQ domain, and requests the main IRQ plus optional ONO IRQ. IRQ handling begins in `max8997_irq_thread()`, which reads `MAX8997_REG_INTSRC`, then reads the relevant PMIC, MUIC, GPIO, or flash status registers. GPIO interrupts are synthesized by comparing the latest GPIO control data with cached `gpio_status`. The handler applies current masks and dispatches mapped nested IRQs with `handle_nested_irq()`. Resume replays the threaded handler to drain latched events.

## Dependencies
The file depends on `linux/mfd/max8997.h`, `linux/mfd/max8997-private.h`, IRQ domain APIs, and register access helpers exported by `max8997.c`.

## Integration Points
`max8997.c` calls `max8997_irq_init()` after creating dummy I2C clients, and passes the resulting `irq_domain` to child drivers through MFD resources. Child drivers request their mapped IRQs by hardware number names from the MAX8997 headers.

## Risks
Fuel gauge interrupts are explicitly not implemented. GPIO status comparison uses cached boolean/control values and can miss edge semantics if `gpio_status` is not updated after handling. Some bulk/read return values are ignored in the threaded handler, so partial I2C failures can lead to stale or empty IRQ reports. The optional ONO IRQ shares the same handler and may create duplicate processing if both lines assert.

## Test and Build Signals
Build with `CONFIG_MFD_MAX8997` and IRQ domain support. Runtime validation should include PMIC power-key, charger, RTC, MUIC cable, and GPIO events, plus suspend/resume event replay.
