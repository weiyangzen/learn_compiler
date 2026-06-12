# Research: sources/linux/drivers/power/supply/cpcap-charger.c

## Purpose
Implements the Motorola CPCAP PMIC USB charger as a `POWER_SUPPLY_TYPE_USB` device named `usb`. It manages charger enable/disable, charge voltage/current limits, cable/inductive path GPIOs, and reverse VBUS output for OTG through an OMAP USB PHY companion.

## Important APIs/Data Structures
Core state is `struct cpcap_charger_ddata`, which holds the parent regmap, IIO channels, delayed works, optional mode GPIOs, `struct phy_companion`, and cached power-supply status, voltage, and input current limit. `struct cpcap_charger_ints_state` snapshots CPCAP interrupt-status bits. Public properties are status, online, constant charge voltage, input current limit, voltage now, and current now; the input current limit and charge voltage are writeable.

## Control Flow
`cpcap_charger_probe()` allocates state, gets the parent regmap, initializes IIO channels, registers the USB power supply, requests named PMIC IRQs, installs the USB comparator, initializes optional GPIOs, then schedules charger detection. IRQs run `cpcap_charger_irq_thread()`, which schedules `cpcap_usb_detect()`. Detection reads PMIC interrupt state and VBUS ADC, checks battery presence through the `"battery"` power supply, converts requested current/voltage into CRM register fields, and enables or disables charging. `cpcap_charger_vbus_work()` handles OTG VBUS switching and disconnects charging paths when feeding VBUS.

## Dependencies
Uses Linux power-supply core, regmap, IIO, GPIO descriptors, platform IRQ resources, Motorola CPCAP MFD register definitions, and OMAP USB PHY companion APIs.

## Integration Points
Consumes the `"battery"` power supply for presence and charge-voltage ceiling. Supplies `"battery"` via `psy_cfg.supplied_to`. Registers `motorola,mapphone-cpcap-charger` OF match and platform alias `cpcap-charger`.

## Risks
State transitions depend on several PMIC status bits and ADC values, so missed or bouncing interrupts can misreport charge completion. `cpcap_charger_get_bat_const_charge_voltage()` silently falls back to cached voltage if the battery supply is absent. OTG mode and charger mode share CRM/VUSBC state and must not race delayed work during shutdown.

## Test/Build Signals
Source-visible build hooks are `module_platform_driver()`, `MODULE_DEVICE_TABLE(of, ...)`, and `MODULE_ALIAS("platform:cpcap-charger")`. Useful runtime signals are power-supply uevents, writable limit properties, IRQ-driven `power_supply_changed()`, and suspend/shutdown paths canceling delayed work and clearing the comparator.
