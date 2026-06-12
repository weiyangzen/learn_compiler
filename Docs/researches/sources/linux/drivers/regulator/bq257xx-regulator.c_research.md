# Research: sources/linux/drivers/regulator/bq257xx-regulator.c

## Purpose
This file implements the regulator subdriver for the TI BQ257xx charger family, currently exposing the charger OTG VBUS output as a regulator. It supports voltage selection, current-limit programming, register-controlled enable, and an optional GPIO that is toggled alongside OTG enable.

## Important APIs and Data Structures
- `struct bq257xx_reg_data` stores the registered regulator device, optional OTG enable GPIO, and a mutable copy of the regulator descriptor.
- `bq25703_vbus_desc` describes the `vbus` regulator: OF match, voltage range, enable register/mask, selector register/mask, and current-capable ops.
- `bq25703_vbus_ops` provides enable, disable, is-enabled, voltage listing/get/set, and current-limit get/set callbacks.
- Bitfield helpers `FIELD_GET()` and `FIELD_PREP()` encode and decode the OTG current register field.

## Control Flow
`bq25703_vbus_get_cur_limit()` reads `BQ25703_OTG_CURRENT`, extracts `BQ25703_OTG_CUR_MASK`, and converts the selector to microamps using `BQ25703_OTG_CUR_STEP_UA`.

`bq25703_vbus_set_cur_limit()` validates the requested min/max range against the supported maximum and zero lower bound. It computes the selector from `max_uA`, rejects cases where selector rounding would fall below `min_uA`, and writes the prepared field to the OTG current register.

`bq25703_vbus_enable()` sets the optional OTG enable GPIO high before calling the generic regmap enable helper. `bq25703_vbus_disable()` sets the GPIO low before calling the generic disable helper.

`bq257xx_reg_dt_parse_gpio()` finds the `regulators` node and `vbus` child, then requests an optional `enable` GPIO from that child. `-ENOENT` is treated as a valid no-GPIO configuration; other GPIO errors are logged but do not abort probe.

`bq257xx_regulator_probe()` mirrors the parent OF node to the platform child, allocates state, copies the static descriptor, parses the optional GPIO, gets the parent regmap, and registers the VBUS regulator.

## Dependencies
- Parent BQ257xx MFD regmap and register constants from `linux/mfd/bq257xx.h`.
- Regulator framework APIs and OF regulator matching.
- GPIO consumer API for optional `enable-gpios` on the `vbus` child node.
- Device tree structure with a `regulators` node containing a `vbus` child if GPIO parsing or OF matching is needed.

## Integration Points
- Platform driver name is `bq257xx-regulator`.
- The registered regulator is named `vbus` and is matched under `regulators`.
- The enable path coordinates an external GPIO with the PMIC register bit, allowing board designs that need both.
- Consumers use standard regulator APIs for voltage, current limit, enable, and status.

## Risks
- GPIO acquisition errors other than `-ENOENT` are logged but do not fail probe, so a board with a broken GPIO spec may register a regulator that only toggles registers.
- Current-limit setting floors from `max_uA / step`; the rounding guard protects the minimum, but callers must provide realistic min/max ranges.
- The implementation is BQ25703-specific in register constants and descriptor values despite the broader BQ257xx driver name.
- The GPIO is driven before the regmap enable/disable operation; if the register write fails, GPIO and hardware register state may briefly diverge.

## Test and Build Signals
- Build should include BQ257xx MFD headers and regulator/GPIO support.
- Probe tests should cover parent regmap absence, no GPIO, valid GPIO, and malformed GPIO cases.
- Runtime tests should verify VBUS voltage selector programming, current-limit rounding rejection, enable/disable with GPIO, and `is_enabled` register status.
