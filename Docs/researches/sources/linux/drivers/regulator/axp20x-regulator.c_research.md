# Research: sources/linux/drivers/regulator/axp20x-regulator.c

## Purpose

`axp20x-regulator.c` is the regulator driver for many X-Powers AXP PMIC variants. It selects a variant-specific descriptor table, registers DCDC/LDO/switch/fixed regulators, configures DCDC switching frequency and work mode from DT, handles polyphase slave suppression, and optionally registers a DRIVEVBUS regulator.

## Important APIs and Data Structures

- Large macro-generated descriptor tables define regulators for AXP20x, AXP22x, AXP313A/AXP323, AXP717, AXP803, AXP806, AXP809, AXP813, and AXP15060 variants.
- Voltage range tables describe discontinuous DCDC and LDO selector ranges for several variants, including AXP803/AXP813 and AXP15060 families.
- Descriptor macros such as `AXP_DESC`, `AXP_DESC_RANGES`, `AXP_DESC_DELAY`, `AXP_DESC_IO`, `AXP_DESC_SW`, and `AXP_DESC_FIXED` encode common regulator patterns.
- `axp20x_set_dcdc_freq()` maps `x-powers,dcdc-freq` to per-variant frequency control registers and clamps to supported ranges.
- `axp20x_set_dcdc_workmode()` maps `x-powers,dcdc-workmode` to per-variant DCDC mode bits.
- `axp20x_is_polyphase_slave()` checks hardware mode registers and skips slave rails in polyphase configurations.

## Control Flow

Probe obtains the parent `struct axp20x_dev`, selects the regulator table and count by `axp20x->variant`, and sets `drivevbus` for variants that support the `x-powers,drive-vbus-en` property. It parses the parent `regulators` node only to set DCDC frequency, ignoring errors after logging.

The registration loop skips polyphase slave regulators and unimplemented AXP813 FLDO3. For internally connected switch/fixed rails, it allocates a descriptor copy and rewrites `supply_name` to the DT-configured name of the upstream regulator registered earlier in the loop. After each regulator is registered, it optionally reads that regulator node's `x-powers,dcdc-workmode` and programs the work mode.

At the end, if `drivevbus` is requested, the driver changes the N_VBUSEN pin function and registers an additional `drivevbus` regulator descriptor.

## Dependencies

- Parent AXP20x MFD state and regmap.
- AXP variant IDs and register definitions from `linux/mfd/axp20x.h`.
- Device-tree parent and regulator child nodes for frequency, work mode, regulator names, and DRIVEVBUS enable.
- Regulator framework and platform-driver registration.

## Integration Points

- Registers platform driver `axp20x-regulator`.
- Supplies many common Allwinner/X-Powers board rails through standard regulator constraints.
- Coordinates with hardware polyphase configuration by suppressing slave regulator registration.
- Uses regulator-name properties to keep internally connected switch/fixed supplies linked to renamed upstream rails.

## Risks

- The file is table-heavy; enum IDs, descriptor array indices, and MFD variant definitions must remain exactly aligned.
- DCDC frequency parse errors are logged but intentionally ignored by probe, so regulator registration can continue with default or previous frequency.
- Workmode programming occurs after regulator registration and logs but does not fail probe on error.
- Polyphase detection ignores `regmap_read()` return values, so failed reads can look like non-polyphase configuration.
- AXP813 FLDO3 is skipped because its supply relationship can switch at runtime, leaving that hardware output unsupported.
- Supply-name rewriting depends on registration order and successful reading of earlier `regulator-name` properties.

## Test and Build Signals

- Built as platform driver `axp20x-regulator`.
- Compile coverage should include all enabled AXP MFD variants and descriptor macros.
- Runtime validation should cover each supported variant table, DCDC frequency DT values including too-low/too-high/fixed-frequency variants, DCDC workmode properties, polyphase master/slave configurations, internally connected supply renaming, DRIVEVBUS registration, and skipped AXP813 FLDO3 behavior.
