# Research: sources/linux/drivers/regulator/ab8500-ext.c

## Purpose
`ab8500-ext.c` supports the ST-Ericsson AB8500 external fixed-voltage regulators, especially VextSupply3. It models three external supplies, handles software/high-power/low-power/hardware-request modes, and registers them with fixed voltage constraints.

## Important APIs/Data Structures
- `enum ab8500_ext_regulator_id` defines three external supplies.
- `struct ab8500_ext_regulator_cfg` carries the `hwreq` mode requirement.
- `ab8500_ext_regulators[]` provides fixed-voltage `regulator_init_data` and default constraints.
- `struct ab8500_ext_regulator_info` stores descriptor data plus AB8500 bank/register/mask/value fields for mode and enable control.
- Ops: `ab8500_ext_regulator_ops` implements enable, disable, is-enabled, set/get mode, set voltage, and list voltage.

## Control Flow
Probe obtains the parent AB8500 MFD object, applies an AB8500 2.x quirk that inverts VextSupply3 LPn values, then loops over all external supplies. For each supply it binds per-regulator info to platform device state, attaches fixed init data, and registers the descriptor. Enable/disable/mode operations update AB8500 bank `0x04`, register `0x08` using `abx500_mask_and_set_register_interruptible()` with the supply's mask and mode value.

## Dependencies
The driver depends on `AB8500_CORE`, ABx500/AB8500 MFD APIs, platform devices, regulator framework, and optional OF matching for `ab8500_ext1` through `ab8500_ext3`.

## Integration Points
Kconfig `REGULATOR_AB8500` builds this object together with `ab8500.o`. The platform driver name is `ab8500-ext-regulator`, and the fixed VextSupply3 consumer supply is `vinvsim` for `sim-detect.0`.

## Risks
The `cfg` pointer is read from `ab8500_ext_regulators[i].driver_data`, but the static init data in this file does not set `driver_data`, so hardware-request behavior is disabled unless modified elsewhere. `set_voltage()` only accepts the fixed constraint range; consumers requesting equivalent but differently bounded ranges get `-EINVAL`. Mode state tracks `info->update_val`, so external register changes may not be reflected in `get_mode()`.

## Test/Build Signals
Build requires AB8500 core and regulator support. Runtime signals include successful registration of VEXTSUPPLY1-3, correct fixed-voltage listing for each constraint, AB8500 2.x quirk application, and observable register updates on enable/disable/mode operations.
