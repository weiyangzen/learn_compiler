# Research: sources/linux/drivers/power/supply/twl6030_charger.c

## Purpose
This TWL6030/TWL6032 charger driver exposes USB charging state, current limits, and voltage through the power-supply framework while programming charger registers from battery information.

## Important APIs and Data Structures
- `struct twl6030_charger_info` stores the USB supply, battery-info constraints, charger IRQ, VUSB IIO channel, watchdog delayed work, current limit, and chip capability flag.
- `struct twl6030_charger_chip_data` distinguishes TWL6030 from TWL6032 extended input-current ranges.
- `twl6030_charger_usb_desc` exposes `STATUS`, `ONLINE`, `VOLTAGE_NOW`, and writable `INPUT_CURRENT_LIMIT`.
- Conversion macros translate battery-info microvolt/microamp values to charger register fields.

## Control Flow
Probe matches chip data, obtains optional VUSB IIO channel, registers `twl6030_usb`, obtains `power_supply_battery_info`, validates or derives charge voltage/current limits, sets up autocancel delayed work, requests a threaded charger IRQ, clears charger control, and invokes the interrupt handler for initial configuration. Interrupts read status registers, notify the USB supply, enable USB charging when VBUS is detected, and start watchdog refresh work. The watchdog periodically refreshes `CONTROLLER_WDG` while logging charger status. Property writes update `INPUT_CURRENT_LIMIT` through `CHARGERUSB_CINLIMIT`.

## Dependencies
The driver depends on TWL MFD I2C helpers, platform IRQ resources, power-supply battery-info data, optional IIO `vusb`, managed delayed-work helpers, and OF match data for compatible selection.

## Integration Points
It binds with OF compatibles `ti,twl6030-charger` and `ti,twl6032-charger`, publishes supply name `twl6030_usb`, and uses generic battery-info bindings attached to the power supply. Userspace can monitor online/status/voltage and set `input_current_limit`.

## Risks
The voltage validation lower bound checks `< 350000`, which is much lower than the register conversion's apparent 3.5 V minimum and may permit invalid battery-info values. `property_is_writeable` logs every query with `dev_info()`, which can be noisy. Some register writes in the interrupt path are best-effort; failed watchdog refreshes are not escalated.

## Test and Build Signals
Build requires TWL, IIO, managed work, and power-supply battery-info APIs. Runtime tests should cover both compatibles, battery-info validation paths, VBUS insert/remove IRQs, watchdog scheduling/canceling, optional VUSB absence, and input-current-limit writes across standard and extended ranges.
