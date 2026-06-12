# Research: sources/linux/drivers/mfd/menelaus.c

## Purpose
This file is the I2C driver for the TI/Nokia Menelaus power-management companion chip. It provides direct register access, interrupt work dispatch, MMC slot control and callbacks, voltage control helpers, regulator sleep configuration, optional RTC support, and device probe/remove.

## Important APIs and Data Structures
The central state is `struct menelaus_chip`, containing the I2C client, work item, masks, handler table, MMC callback, RTC state when enabled, and `vcore_hw_mode`. Exported APIs include `menelaus_set_mmc_opendrain()`, `menelaus_set_slot_sel()`, `menelaus_set_mmc_slot()`, `menelaus_register_mmc_callback()`, `menelaus_unregister_mmc_callback()`, `menelaus_set_vmem()`, `menelaus_set_vio()`, `menelaus_set_vmmc()`, `menelaus_set_vaux()`, and `menelaus_get_slot_pin_states()`. Voltage tables use `struct menelaus_vtg` and `struct menelaus_vtg_value`.

## Control Flow
Probe enforces a singleton through `the_menelaus`, reads the revision, acks and masks all interrupts, sets MMC output strength, requests the parent IRQ if present, initializes the mutex and work item, detects VCORE mode, runs optional platform late init, and initializes RTC support if configured. The IRQ handler disables the parent IRQ and schedules `menelaus_work()`, which reads status registers, masks and acks each pending source, invokes a registered handler, reenables the source, and finally reenables the parent IRQ. MMC callbacks install handlers for card-detect and DAT1 lines. RTC operations read/write BCD time and alarm registers and reuse the interrupt-work mechanism for alarm/update events.

## Dependencies
The file depends on I2C SMBus and raw I2C transfers, workqueues, RTC class APIs when `CONFIG_RTC_DRV_TWL92330` is enabled, BCD helpers, and public Menelaus MFD platform data.

## Integration Points
External board and MMC code call the exported Menelaus helpers through symbols. Optional platform data can provide a `late_init()` callback. RTC registration creates an RTC class device from the same I2C parent.

## Risks
The global singleton `the_menelaus` prevents multiple devices and makes exported helpers unsafe before probe or after remove. Several register writes ignore return values during probe setup. `menelaus_work()` calls handlers while holding `the_menelaus->lock`, so callbacks that call back into locked helpers can deadlock. Remove calls `free_irq()` even if no IRQ was requested. Some exported voltage APIs such as `menelaus_set_vdcdc()` and `menelaus_set_regulator_sleep()` are not exported in this file despite being non-static.

## Test and Build Signals
Build with I2C and optional `CONFIG_RTC_DRV_TWL92330`. Runtime validation includes revision logging, interrupt work dispatch, MMC card-detect callbacks, voltage register programming with stabilization delay, and RTC alarm/update behavior.
