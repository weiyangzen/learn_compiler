# Research: sources/linux/drivers/regulator/da903x-regulator.c

## Purpose

`da903x-regulator.c` provides regulator support for Dialog/Marvell DA9030, DA9034, and DA9035 PMIC families. It maps platform-device regulator IDs to static voltage/current-control metadata, implements DA903x register operations through the MFD helper API, handles special voltage-selection quirks, and registers each PMIC rail with the regulator core.

## Important APIs and Data Structures

- `struct da903x_regulator_info` contains a `struct regulator_desc`, maximum voltage, voltage register/shift/bit width, optional update register/bit for DVC rails, and enable register/bit.
- Register macros define DA9030, DA9034, and DA9035 PMIC register addresses, including voltage selector registers, enable/override registers, DVC update registers, and DA9030 LDO unlock masks.
- Descriptor-construction macros:
  - `DA903x_LDO()` creates linear LDO descriptors.
  - `DA903x_DVC()` creates dynamic-voltage-control descriptors with update bits.
  - PMIC-specific wrappers expand names and IDs for DA9030/DA9034/DA9035.
- Operation sets include generic LDO ops, DA9030 LDO14 special ops, DA9030 LDO1/LDO15 unlock ops, DA9034 DVC ops, and DA9034 LDO12 linear-range ops.
- `da903x_regulator_info[]` is the central table of supported rails across the three PMIC variants.

## Control Flow

- Platform probe receives a regulator ID in `pdev->id`, finds the matching metadata through `find_regulator_info()`, applies any descriptor quirk overrides, builds `regulator_config`, and registers the rail with `devm_regulator_register()`.
- Common voltage selector writes use `da903x_update()` on `info->vol_reg` with a shifted selector mask. Reads use `da903x_read()` and unshift the selector.
- Enable and disable call `da903x_set_bits()` or `da903x_clr_bits()` on the configured enable register/bit. Enabled-state reads the same register and bit.
- DA9030 LDO1 and LDO15 writes must set unlock bits and perform the update twice via `da9030_set_ldo1_15_voltage_sel()`.
- DA9030 LDO14 has non-linear selector semantics: selectors with bit `0x4` count downward from the midpoint, while others count upward. Dedicated list/map callbacks implement this layout.
- DA9034 DVC rails write the voltage selector and then set an update bit in an update register so the new voltage takes effect.
- DA9034 LDO12 is converted at probe time to a two-range linear descriptor using `da9034_ldo12_ranges`.
- Driver init registers the platform driver at `subsys_initcall()`, and module exit unregisters it.

## Dependencies

- The driver depends on the DA903x MFD API from `<linux/mfd/da903x.h>` for `da903x_read()`, `da903x_update()`, `da903x_set_bits()`, and `da903x_clr_bits()`.
- It uses the platform bus, module/init infrastructure, and regulator core helpers for linear voltage mapping.
- Init data is supplied through platform data attached to each platform device, not through explicit OF matching in this file.

## Integration Points

- The parent MFD creates platform devices named `"da903x-regulator"` with IDs matching DA903x regulator IDs.
- `to_da903x_dev()` climbs from the regulator device to the PMIC parent device expected by the MFD register helpers.
- The regulator core consumes static descriptors and invokes operation sets based on the selected quirk path.
- Board machine data provides consumer supplies and constraints through `dev_get_platdata(&pdev->dev)`.

## Risks

- `find_regulator_info()` searches one shared static table and mutates descriptor fields for quirks at probe time. Repeated probes of the same static entry can observe already-modified ops/ranges.
- Fixed-voltage rails use `vol_reg = INVAL`; common set/get callbacks guard only through `n_voltages == 1`, so adding fixed entries with writable ops would be unsafe.
- `check_range()` in the LDO14 mapping validates only `min_uV` against the descriptor range and does not directly check whether `max_uV` can contain the selected voltage.
- DA9030 LDO14 mapping/listing is bespoke and easy to regress because selector ordering is not monotonic.
- `to_da903x_dev()` assumes a specific parent hierarchy; changes in MFD child layout would break register access.
- Platform IDs must match the table's `desc.id`; invalid IDs produce probe failure.

## Test and Build Signals

- Build signals require DA903x MFD headers and helper symbols plus regulator core linear helper availability.
- Probe tests should cover valid and invalid platform IDs, DA9030 LDO1/LDO15 unlock handling, DA9030 LDO14 special ops selection, and DA9034 LDO12 range override.
- Runtime tests should verify selector-to-voltage mapping, DVC update-bit writes after selector writes, enable bit set/clear/read behavior, fixed-voltage behavior, and platform-data constraints.
- Regression tests should include all DA9030/DA9034/DA9035 rail IDs represented in `da903x_regulator_info[]`.
