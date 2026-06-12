# Research: sources/linux/drivers/regulator/da9211-regulator.h

## Purpose

`da9211-regulator.h` defines private register addresses and bit masks for the DA9211 regulator-family driver.

## Important APIs and Data Structures

- Page-selection macros define the selector register, mask, shift, page values, repeat write mode, and revert behavior.
- Status/event/mask registers define GPIO, UVLO, power-good, temperature, and over-current bits.
- Buck register macros define BUCKA/BUCKB control, current limit, configuration, phase selection, max voltage, and VBUCK selector registers.
- GPIO macros describe pin function, type, and mode fields.
- `DA9211_SLAVE_SEL` in `CONFIG_E` is used by the C driver to distinguish one- and two-buck configurations.

## Control Flow

The header has no executable logic. It provides constants used for regmap paging, volatile-register selection, descriptor construction, chip configuration checking, mode/current-limit updates, and IRQ event handling in `da9211-regulator.c`.

## Dependencies

- Included by `da9211-regulator.c`.
- Assumes standard Linux bit/mask usage from the includer.

## Integration Points

- Supplies descriptor register addresses for BUCKA and BUCKB.
- Supplies event and mask bits used by the over-current IRQ path.
- Supplies the device configuration bit used to validate DT/platform-data regulator count.

## Risks

- Several masks are raw field masks and require callers to shift values correctly.
- The C driver currently uses only a subset of defined event bits; adding temperature or power-good notifications needs care around clear semantics.
- Paged address limits must stay consistent with `da9211_regmap_range[]`.

## Test and Build Signals

- Compile-test through `da9211-regulator.c`.
- Regmap tests should confirm page selector behavior for registers above the base window, especially `DEVICE_ID`.
- Hardware or emulated tests should verify over-current mask/event bits and `CONFIG_E` one-/two-output detection.
