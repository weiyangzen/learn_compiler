# Research: sources/linux/drivers/power/supply/max14656_charger_detector.c

## Purpose
This file implements an I2C USB charger detector driver for Maxim MAX14656/AL32. It detects charger type, updates the power-supply type dynamically, and reports online/model/manufacturer state.

## Important APIs and Data Structures
`struct max14656_chip` stores the I2C client, registered detector power supply, mutable descriptor, delayed IRQ work, IRQ number, and online state.

`enum max14656_chg_type` enumerates detected charger classes. `chg_type_props[]` maps those hardware classes to power-supply types such as USB, USB_CDP, USB_DCP, or unknown.

`max14656_hw_init()` validates the vendor ID and programs control/interrupt mask registers. `max14656_irq_worker()` block-reads device/status registers, interprets VBUS valid and charger type bits, updates `psy_desc.type`, updates `online`, and emits `power_supply_changed()`.

## Control Flow
`max14656_probe()` requires a valid IRQ and SMBus byte-data support, allocates state, initializes the descriptor, initializes hardware, registers the power supply, initializes autocancel delayed work, requests the IRQ, enables IRQ wake, and schedules an initial delayed detection after two seconds.

At runtime the IRQ handler delays work by 100 ms to debounce/allow detection, and the worker refreshes online/type state from status registers.

## Dependencies
The driver depends on I2C SMBus byte/block operations, devm delayed work helpers, a required IRQ, wake-capable IRQ support, OF/I2C match tables, and the power-supply class.

## Integration Points
I2C ID and OF compatible are `"max14656"` and `"maxim,max14656"`. Source-local registration uses `module_i2c_driver(max14656_i2c_driver)`. User space observes type and online changes through the power-supply device named `"max14656"`.

## Risks
Probe fails without an IRQ even though basic polling could theoretically work. `max14656_read_block_reg()` only treats negative SMBus return values as errors, not short reads. The driver mutates `psy_desc.type` at runtime, so consumers must tolerate type changes after registration.

## Test and Build Signals
Build signals visible in this source are `module_i2c_driver()`, I2C/OF device tables, and module metadata. Runtime signals include vendor ID validation, initial delayed detection, IRQ-driven online/type changes, and wake IRQ enablement. No file-local tests are included.
