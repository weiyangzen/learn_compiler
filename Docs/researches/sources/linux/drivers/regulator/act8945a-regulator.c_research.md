# Research: sources/linux/drivers/regulator/act8945a-regulator.c

## Purpose

`act8945a-regulator.c` registers the ACT8945A PMIC's three DCDC regulators and four LDO regulators as a platform child of the ACT8945A MFD. It supports voltage selection, enable/disable, normal/standby mode control, hibernate suspend policy, and shutdown behavior.

## Important APIs and Data Structures

- `struct act8945a_pmic` stores the parent regmap and cached operating mode for each regulator ID.
- ACT8945A register definitions cover DCDC/LDO voltage selector, control, suspend, system control, and expert unlock registers.
- `act8945a_voltage_ranges[]` maps 64 selector values across 600 mV to 4 V using three linear ranges.
- `act8945a_ops` combines regulator core regmap helpers with custom mode and suspend callbacks.
- `act8945a_regulators[]` and `act8945a_alt_regulators[]` differ in whether DCDC rails use `VSET1` or `VSET2`, selected by the parent DT property `active-semi,vsel-high`.

## Control Flow

Probe allocates state, obtains the parent MFD regmap with `dev_get_regmap()`, chooses normal or alternate descriptor arrays, mirrors the parent OF node onto the platform device, and registers every regulator with shared `regulator_config` driver data.

`act8945a_set_mode()` maps regulator core normal/standby modes to bit 5 in rail control registers. DCDC rails set bit 5 for normal, while LDO rails set bit 5 for standby. The chosen mode is cached in `op_mode[]` and returned by `act8945a_get_mode()`.

Suspend callbacks call `act8945a_set_suspend_state()`, which writes rail-specific fixed values to `*_SUS` registers and optionally sets bit 4 to request enable during hibernate. Driver probe finishes by unlocking expert registers. PM suspend writes `ACT8945A_SYS_CTRL` to request suspend mode on the next PWRHLD transition, and shutdown writes zero to request full PMIC shutdown.

## Dependencies

- Parent ACT8945A MFD regmap.
- Device-tree parent node for `active-semi,vsel-high` and child regulator matching under `regulators`.
- Regulator framework regmap helpers, platform-driver API, and simple PM ops.
- DT binding constants from `dt-bindings/regulator/active-semi,8945a-regulator.h`.

## Integration Points

- Registers as platform driver `act8945a-regulator`.
- Complements the ACT8945A charger driver by handling voltage regulators from the same PMIC.
- Exposes supply names `vp1`, `vp2`, `vp3`, `inl45`, and `inl67` through regulator descriptors.
- Participates in system suspend and shutdown via platform PM/shutdown hooks.

## Risks

- `get_mode()` returns the cached `op_mode[]`, so external PMIC register changes are not reflected.
- Mode bit semantics differ between DCDC and LDO rails, which makes ID/register mapping mistakes dangerous.
- Probe unlocks expert registers after regulator registration; any consumer activity before unlock completion would depend on already-accessible registers.
- Shutdown and suspend write fixed system-control values with no readback validation.

## Test and Build Signals

- Built as the ACT8945A regulator platform driver.
- Build coverage should include the ACT8945A MFD and the regulator DT binding constants.
- Runtime validation should cover both `VSET1` and `VSET2` selection, each regulator's enable and voltage selector, normal/standby mode mapping for DCDC versus LDO rails, hibernate suspend enable/disable writes, PM suspend, and shutdown.
