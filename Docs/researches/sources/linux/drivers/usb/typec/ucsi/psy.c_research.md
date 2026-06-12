# Research: sources/linux/drivers/usb/typec/ucsi/psy.c

## Purpose
This file exposes UCSI connector source-power information through the Linux power-supply class. It reports USB type, online state, voltage/current limits, negotiated current, scope, charge type, and charging status based on cached UCSI connector status, RDO, and source PDOs.

## Important APIs and Data Structures
`ucsi_psy_props` lists the exported power-supply properties. The getter family maps UCSI state to `POWER_SUPPLY_PROP_*` values: `ucsi_psy_get_scope()`, `ucsi_psy_get_status()`, `ucsi_psy_get_online()`, voltage getters, current getters, `ucsi_psy_get_usb_type()`, and `ucsi_psy_get_charge_type()`.

The public functions are `ucsi_register_port_psy()`, `ucsi_unregister_port_psy()`, and `ucsi_port_psy_changed()`. They operate on `struct ucsi_connector`, using its cached `status` bitmap, `rdo`, `src_pdos`, `num_pdos`, and `psy_desc`.

## Control Flow
Port registration creates a power-supply named `ucsi-source-psy-<dev><connector>`. Property reads inspect the current connector cache. PD voltage/current values come from fixed PDOs and the selected RDO index; non-PD Type-C current modes fall back to default, 1.5 A, or 3.0 A constants. Power-supply change notifications are sent by core connector handling when power mode, BC state, sink path, PDOs, or connection state changes.

## Dependencies
The file depends on power-supply APIs, device properties, USB PD PDO/RDO helpers, and UCSI bitfield accessors in `ucsi.h`. It is built into `typec_ucsi` only when power-supply support is configured; otherwise stubs in `ucsi.h` make callers no-ops.

## Integration Points
`ucsi_register_port()` registers the per-connector power supply. `ucsi_pwr_opmode_change()`, `ucsi_get_src_pdos()`, connector-change handling, and disconnect paths call `ucsi_port_psy_changed()` to notify userspace. The `scope` property can come from device property or from UCSI capability attributes.

## Risks
The code assumes fixed PDOs when computing voltage/current from PD capabilities, so variable, battery, or augmented PDOs may be underreported. Cached data must be refreshed by the core before property reads to avoid stale values. `rdo_index()` values outside available PDOs produce zero voltage now but current now still comes directly from RDO operating current.

## Test and Build Signals
Build requires `CONFIG_POWER_SUPPLY`. Runtime signals are creation of UCSI USB power supplies, correct `USB_TYPE_C` versus `USB_PD` reporting, current and voltage changes after PD negotiation, and `power_supply_changed()` notifications on plug, role, power mode, BC, and sink-path events.
