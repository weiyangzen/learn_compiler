# Research: sources/linux/drivers/regulator/pbias-regulator.c

## Purpose

This driver exposes TI OMAP PBIAS blocks as simple voltage regulators, primarily for MMC and SIM bias rails. It maps SoC-specific syscon offsets and bitfields into regulator descriptors with two selectable voltages.

## Important APIs and Data Structures

- `struct pbias_reg_info` describes enable bits, disable values, voltage-mode bit, enable time, name, and voltage table for one PBIAS rail.
- `struct pbias_of_data` supplies the syscon offset for each SoC compatible.
- `pbias_matches[]` maps child names to static `pbias_reg_info` entries for OMAP2430 MMC, OMAP3 SIM, OMAP4 MMC, and OMAP5 MMC.
- `pbias_regulator_voltage_ops` uses standard regmap voltage table and enable helpers.

## Control Flow

Probe calls `of_regulator_match()` against the platform node to find matching regulator children, allocates one descriptor per matched rail, obtains the syscon regmap through the `syscon` phandle, determines the register offset from OF match data or legacy memory resource data, and then registers each matched rail. Each descriptor uses the same offset for voltage select and enable control, with bit masks and values supplied by the selected `pbias_reg_info`.

## Dependencies

The driver depends on OF regulator matching, syscon regmap lookup, regulator core regmap helpers, and platform resources for legacy offset fallback. Compatible strings include `ti,pbias-omap`, `ti,pbias-omap2`, `ti,pbias-omap3`, `ti,pbias-omap4`, `ti,pbias-omap5`, and `ti,pbias-dra7`.

## Integration Points

Regulator child names must match entries in `pbias_matches`. Board DT must provide a `syscon` phandle and, for non-legacy compatibles, match data that supplies the offset. Consumers see regulators named according to the `pbias_reg_info` such as `pbias_mmc_omap4`.

## Risks

`pbias_matches[]` is a static array modified in place by `of_regulator_match()`, so the devres cleanup path is important for OF node references and repeated probe behavior. Legacy DT fallback uses a memory resource start value as an offset and emits a warning, so old bindings may behave differently from modern `pbias_of_data` compatibles. The descriptor pointer increments through an allocated array while reusing `cfg`; errors in count handling could associate init data with the wrong descriptor.

## Test and Build Signals

Build should include syscon, regmap, OF, and regulator support. Probe tests should cover each compatible offset, missing `syscon` phandle, legacy resource fallback, and all four child match names. Runtime tests should verify 1.8 V to 3.0/3.3 V selector changes, enable/disable bit programming, and correct disable values for OMAP4/OMAP5 rails.
