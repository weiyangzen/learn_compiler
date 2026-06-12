# Research: sources/linux/drivers/regulator/cpcap-regulator.c

## Purpose

`cpcap-regulator.c` is the Motorola CPCAP PMIC regulator driver. It registers the CPCAP switchers and LDO-like voltage rails with the regulator core using regmap-backed operations, per-SoC voltage tables, enable/mode masks, assignment registers, and device-tree matching. It supports Motorola mapphone/OMAP4, generic Motorola, and Xoom/Tegra2-oriented CPCAP configurations.

## Important APIs and Data Structures

- `struct cpcap_regulator` wraps a `struct regulator_desc` plus `assign_reg` and `assign_mask`, which are used for resource assignment/off-mode handling.
- `struct cpcap_ddata` stores the parent PMIC `regmap`, device pointer, and selected SoC regulator table.
- `enum cpcap_regulator_id` indexes all supported rails from `CPCAP_SW1` through `CPCAP_VAUDIO`.
- `CPCAP_REG()` builds each `regulator_desc` with name, OF match name, `regulators` node, `REGULATOR_VOLTAGE` type, voltage table, vsel/enable registers, enable/disable values, ramp delay, and `cpcap_map_mode()`.
- Voltage tables describe rail-specific selector values, including quirked tables such as `vrf1_val_tbl` ordering and `unknown_val_tbl` placeholders used to skip unavailable/unknown rails.
- `cpcap_regulator_ops` provides enable, disable, regmap enable-state, voltage table listing/mapping, regmap voltage selector get/set, and mode get/set.

## Control Flow

- Device-tree matching selects one of the static SoC tables via `of_device_get_match_data()`. The plain `"motorola,cpcap-regulator"` entry has no `.data`, so probe rejects it with `-ENODEV`.
- Probe allocates `cpcap_ddata`, obtains the parent PMIC regmap with `dev_get_regmap()`, saves the selected table, and iterates up to `CPCAP_NR_REGULATORS` until a sentinel with no name.
- Entries whose voltage table is `unknown_val_tbl` are intentionally skipped instead of registered.
- Each real entry is registered with `devm_regulator_register()`, passing the shared regmap and the specific `struct cpcap_regulator` as driver data.
- `cpcap_regulator_enable()` first calls `regulator_enable_regmap()`. If the descriptor's `enable_val` includes `CPCAP_REG_OFF_MODE_SEC`, it also sets the assignment bit; if that update fails, it disables the regulator again.
- `cpcap_regulator_disable()` clears the assignment bit before disabling when off-mode secondary behavior is active. If the final regmap disable fails, it tries to restore the assignment bit.
- Mode mapping treats `CPCAP_BIT_AUDIO_LOW_PWR` as `REGULATOR_MODE_STANDBY` and the zero normal-mode value as `REGULATOR_MODE_NORMAL`. Get/set mode read and update the low-power bit in the enable register.

## Dependencies

- The driver depends on the CPCAP MFD definitions in `<linux/mfd/motorola-cpcap.h>` for register addresses and IDs.
- It uses regmap, platform driver infrastructure, OF matching, module support, and the regulator core's regmap helper operations.
- Device-tree nodes are expected to use compatible strings from `cpcap_regulator_id_table`, with regulator child nodes matched by descriptor `of_match` names under a `regulators` node.

## Integration Points

- The parent CPCAP MFD device supplies the regmap used for all register access.
- The regulator core consumes `regulator_desc` metadata and calls `cpcap_regulator_ops` for runtime operations.
- Board/DT constraints decide which rails are requested, their voltage limits, modes, boot state, and supply relationships.
- Resource assignment registers integrate PMIC rail state with SoC idle/off-mode behavior, especially for OMAP4 SW5 and other rails using assignment masks.

## Risks

- The compatible `"motorola,cpcap-regulator"` does not carry match data, so using it alone causes probe failure. Boards need one of the data-bearing compatible strings.
- `cpcap_regulator_get_mode()` ignores the return value from `regmap_read()`, so a read failure can leave `value` undefined from a C perspective.
- Some entries use assignment mask `0xffff` for VSIM/VSIMCARD, meaning assignment updates are broad and depend on the table values being correct.
- Voltage tables contain zero entries for some rails and non-monotonic quirks; consumers relying on generic assumptions about increasing voltages may behave unexpectedly unless they use the provided mapping/list helpers.
- Off-mode secondary assignment rollback is best effort. If restore operations fail after a disable error, the hardware assignment state may not match regulator state.
- Unknown table entries are skipped, so requested supplies for those rails will defer or resolve to dummy supplies depending on global constraints.

## Test and Build Signals

- Build signals require CPCAP MFD headers, regmap, OF, and regulator core helper availability.
- Probe tests should verify each supported compatible selects the expected table, skips unknown entries, and registers all known rail descriptors successfully.
- Runtime tests should cover enable/disable with and without `CPCAP_REG_OFF_MODE_SEC`, voltage selector get/set through regmap fields, standby/normal mode transitions, and ramp-delay metadata.
- DT validation should confirm `regulators` child nodes match descriptor names such as `SW5`, `VCAM`, `VUSB`, and `VAUDIO`, and that board constraints do not request skipped unknown rails.
