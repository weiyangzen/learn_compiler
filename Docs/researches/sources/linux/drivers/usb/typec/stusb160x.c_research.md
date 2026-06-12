# Research: sources/linux/drivers/usb/typec/stusb160x.c

## Purpose
This file implements the STMicroelectronics STUSB160x Type-C controller I2C driver. It registers a Type-C port, manages optional VDD/VSYS/VCONN regulators, handles attach/detach interrupts, and updates Type-C power/data/VCONN roles plus USB role-switch state.

## Important APIs/Data Structures
- `struct stusb160x` stores device/regmap/regulators, Type-C port capability, active partner, power mode, VBUS state, and USB role switch.
- Regmap callbacks define readable, writeable, volatile, and precious registers for the STUSB1600 register range.
- `stusb160x_get_caps()` reads hardware default Type-C capabilities.
- `stusb160x_get_fw_caps()` applies connector fwnode overrides such as `power-role` and `typec-power-opmode`.
- `stusb160x_attach()` and `stusb160x_detach()` manage partner registration, role reporting, VBUS supply state, and role switch changes.
- `stusb160x_irq_handler()` handles CC attach transition alerts.

## Control Flow
Probe initializes regmap and regulators, obtains the `connector` fwnode, purges absent fwnode links for legacy DT compatibility, selects the main supply, reads hardware capabilities, applies firmware overrides, initializes chip registers, registers the Type-C port, and either configures IRQ-driven attach handling or statically enables source VBUS when no IRQ exists. Suspend masks interrupts; resume syncs regcache, reconciles attach state, and unmasks CC connection alerts. Removal unregisters any partner and port and disables active regulators.

## Dependencies
The driver depends on I2C/regmap, regulator framework, Type-C class, USB role switch framework, fwnode property parsing, and power-management helpers.

## Integration Points
It integrates through a `connector` child node for Type-C capabilities and optional role switch, Type-C partner registration on attach, regulator-controlled VBUS/VCONN, and the I2C match compatible `st,stusb1600`.

## Risks
The file as present contains apparent textual defects: duplicated `static bool stusb160x_get_vconn(struct stusb160x *chip)` and an extra closing brace in `stusb160x_get_caps()`, both likely compile blockers. Runtime risks include regulator state asymmetry between IRQ and no-IRQ modes, limited PD support because the driver explicitly rejects `TYPEC_PWR_MODE_PD` in firmware configuration, and attach/detach correctness depending on precious transition registers being read in the intended order.

## Test/Build Signals
Build should catch the duplicated function signature and stray brace. Runtime validation should cover probe with optional regulators present/absent, connector fwnode override parsing, initial attached-state handling, attach/detach IRQs, suspend/resume reconciliation, and USB role-switch updates.
