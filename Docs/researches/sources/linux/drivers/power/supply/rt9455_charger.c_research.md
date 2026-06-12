# Research: sources/linux/drivers/power/supply/rt9455_charger.c

## Purpose

This file implements the Richtek RT9455 charger driver. It exposes a USB charger power supply, configures charger current/voltage/termination/input limits from firmware, handles charger and boost faults through IRQ registers, optionally reacts to USB PHY role events to switch between charge and boost modes, and uses delayed work to handle power-ready debounce, maximum charging time, and battery-presence polling.

## Important APIs/Data Structures

- `enum rt9455_fields` and `rt9455_reg_fields[]` describe all register fields used by the driver.
- `struct rt9455_info` stores the I2C client, regmap, allocated regmap fields, power supply, optional USB PHY notifier, delayed works, and configured battery/boost voltages.
- Lookup tables such as `rt9455_ichrg_values[]`, `rt9455_voreg_values[]`, `rt9455_vmreg_values[]`, `rt9455_mivr_values[]`, and `rt9455_iaicr_values[]` map register selectors to real-world units.
- `rt9455_hw_init()` resets the chip and programs charger defaults.
- `rt9455_irq_handler_thread()` dispatches IRQ1/IRQ2/IRQ3 processing and notifies userspace when relevant.
- `rt9455_charger_desc` registers the `rt9455-charger` USB supply.

## Control Flow

`rt9455_probe()` checks SMBus byte-data support, allocates state, creates the regmap and all regmap fields, reads mandatory and optional firmware properties, optionally registers a USB PHY notifier, initializes delayed work objects, registers the power supply, requests the threaded IRQ, and finally calls `rt9455_hw_init()`.

Firmware discovery requires output charge current, end-of-charge percentage, battery regulation voltage, and boost output voltage. MIVR and average input current regulation are optional and default to 4.5 V and 500 mA.

`rt9455_hw_init()` performs a register reset, enables termination and battery detection, disables the hardware safety timer, programs charge current, end-of-charge percentage, VOREG, VMREG, MIVR, and IAICR, selects software IAICR control, and masks the MIVR interrupt.

IRQ handling reads all three IRQ registers. IRQ1 covers thermal/input/battery-absence faults and can schedule battery-presence polling. IRQ2 covers charger plug/unplug, battery OVP, charge termination, recharge, timer, thermal regulation, and MIVR events. IRQ3 covers boost faults and forces the charger back to charge mode. Delayed work handles CHRVPI debounce through PWR_RDY, disables charging after six hours, and polls for battery reconnection.

When USB PHY support is enabled, USB events adjust IAICR and switch OPA mode between charge and boost, restoring the correct VOREG/boost-voltage encoding before mode changes.

## Dependencies

- I2C adapter supporting `I2C_FUNC_SMBUS_BYTE_DATA`.
- Firmware via either Device Tree or ACPI.
- Mandatory properties: `richtek,output-charge-current`, `richtek,end-of-charge-percentage`, `richtek,battery-regulation-voltage`, and `richtek,boost-output-voltage`.
- Optional properties: `richtek,min-input-voltage-regulation` and `richtek,avg-input-current-regulation`.
- Client IRQ line.
- Optional USB PHY notifier support under `CONFIG_USB_PHY`.

## Integration Points

- Registers a USB power supply named `rt9455-charger` supplying `main-battery`.
- Supports OF compatible `richtek,rt9455`, I2C ID `rt9455-charger`, and ACPI ID `RT945500`.
- Integrates with USB PHY events for OTG boost behavior when available.
- Uses `REGCACHE_MAPLE` regmap caching with custom writable/volatile register rules.

## Risks

- Many state transitions depend on interrupt status registers that may be clear-on-read or latched by hardware; incorrect mask handling can suppress future events.
- The driver disables the hardware safety timer and replaces it with software delayed work, so workqueue cancellation/scheduling correctness is safety-relevant.
- Battery reconnection does not have a direct interrupt, so reconnection detection relies on 60-second polling after an absence event.
- Optional USB PHY registration failure does not fail probe, leaving boost/charge role transitions unmanaged by this path.
- The IRQ handler may run before the power supply is registered; it guards `power_supply_changed()` but early events may still only be logged.

## Test/Build Signals

- Build should validate I2C, regmap-field, ACPI/OF property, power-supply, delayed work, interrupt, and optional USB PHY paths.
- Probe tests should cover missing mandatory firmware properties, bad I2C functionality, regmap-field allocation failure, missing IRQ, and failed hardware init.
- Runtime tests should exercise charger plug/unplug debounce, max charging timeout disablement, battery absence/reconnection polling, boost faults, USB PHY events, and all exposed power-supply properties.
