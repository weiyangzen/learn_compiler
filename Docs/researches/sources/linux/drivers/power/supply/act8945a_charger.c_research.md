# Research: sources/linux/drivers/power/supply/act8945a_charger.c

## Purpose

`act8945a_charger.c` is a power-supply driver for the Active-semi ACT8945A PMIC charger. It reports charger state, charge type, health, capacity level, current limit, model, manufacturer, and dynamic supply type by reading ACT8945A charger registers and optional GPIO inputs.

## Important APIs and Data Structures

- `struct act8945a_charger` owns the registered power supply, mutable `power_supply_desc`, parent regmap, status-change work, init flag, and optional `lbo` and `chglev` GPIOs.
- Register definitions cover `ACT8945A_APCH_CFG`, `ACT8945A_APCH_STATUS`, `ACT8945A_APCH_CTRL`, and `ACT8945A_APCH_STATE`.
- `act8945a_charger_props[]` lists exported properties: status, charge type, technology, health, capacity level, current max, model name, and manufacturer.
- `act8945a_charger_config()` reads device-tree policy values and programs charger configuration.
- `act8945a_work()` recalculates the descriptor type and emits a power-supply change event.

## Control Flow

Probe allocates state, gets the parent regmap, runs charger configuration, reads the first device-tree IRQ, fills the dynamic power-supply descriptor, determines initial supply type, registers the power supply, requests the main IRQ, stores platform data, initializes status-change work, enables charger interrupts in the PMIC, and sets `init_done`.

The configuration path requires an OF node. It preserves the hardware suspend-charge bit, claims optional `active-semi,lbo` and `active-semi,chglev` GPIOs, requests an IRQ for `lbo` when available, reads optional properties for input overvoltage threshold, precondition timeout, and total timeout, maps them to register bitfields, and writes `ACT8945A_APCH_CFG`.

Property getters read charger status and state registers. Charging state maps precharge/fast/end-of-charge/disabled hardware states to power-supply status. Charge type maps precharge to trickle, fast to fast, EOC to none, and disabled/input-present cases to none or unknown. Health checks suspended charging, input status, temperature data, timer data, and overvoltage conditions. Capacity level combines charger state with the low-battery GPIO. Current max combines AC/USB input detection, charge state, and `chglev` GPIO level.

Interrupts schedule work only after initialization. Work updates `charger->desc.type` between mains, USB, and battery based on input detection and then calls `power_supply_changed()`. Remove clears `init_done` and cancels pending work.

## Dependencies

- Parent ACT8945A MFD must provide a regmap.
- Device tree must provide a charger node and a primary IRQ; optional properties configure charger thresholds and timers.
- Optional GPIO descriptors named `active-semi,lbo` and `active-semi,chglev` influence capacity level and current limit.
- Linux power-supply, platform-driver, OF, IRQ, GPIO consumer, and regmap APIs.

## Integration Points

- Registers a power supply named `act8945a-charger`.
- Dynamically exposes the power-supply type as mains, USB, or battery depending on ACT8945A input state.
- Uses PMIC interrupt status and optional GPIO IRQs to notify userspace when state changes.
- Relies on parent MFD probing and regmap setup, so this driver is a child of the ACT8945A PMIC device.

## Risks

- `devm_gpiod_get_optional()` may return NULL for optional GPIOs, but the code passes `charger->lbo_gpio` to `gpiod_to_irq()` and reads both GPIOs without explicit NULL guards; platforms omitting these GPIOs may be fragile.
- Dynamic mutation of `power_supply_desc.type` is unusual; consumers caching type may not notice changes except through `power_supply_changed()`.
- Configuration values are accepted only as exact cases; unsupported DT values silently fall back to defaults for each switch.
- The IRQ for `lbo` logs failure as informational and continues, reducing notification fidelity.
- `act8945a_enable_interrupt()` writes both control and status registers; incorrect register semantics would affect interrupt latching.

## Test and Build Signals

- Built by `obj-$(CONFIG_BATTERY_ACT8945A) += act8945a_charger.o`.
- Kconfig entry `BATTERY_ACT8945A` depends on `MFD_ACT8945A || COMPILE_TEST`.
- Runtime validation should exercise DT configuration defaults and overrides, main IRQ and LBO IRQ notifications, all charger states, AC versus USB input selection, absent/present GPIO configurations, and reported current maxima.
