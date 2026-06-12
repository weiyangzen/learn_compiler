# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson8-pmx.c

## Purpose

This file implements the first-generation Meson pinmux operations used by Meson8-family SoC descriptions. It programs one mux-enable bit per non-GPIO group and disables conflicting groups that share selected pins.

## Important APIs/Data Structures

- `meson8_pmx_disable_other_groups()` scans all groups and clears mux bits for groups using a target pin, except an optional selected group.
- `meson8_pmx_set_mux()` is the pinmux `.set_mux` callback for function/group selection.
- `meson8_pmx_request_gpio()` clears all mux groups using a pin when the pin is requested as GPIO.
- `meson8_pmx_ops` exports `set_mux`, common function enumeration callbacks, and GPIO request enable handling.
- Group-specific data is interpreted as `struct meson8_pmx_data` from `pinctrl-meson8-pmx.h`.

## Control Flow

- The pinctrl core calls `.set_mux` with a function selector and group selector.
- The selected group's pins are iterated, and all other mux groups sharing those pins are disabled first to avoid conflicting alternate functions.
- If the selected function is not selector zero, the selected group's mux bit is set in `pc->reg_mux`.
- GPIO requests call `meson8_pmx_disable_other_groups()` with `sel_group = -1`, clearing all alternate-function bits for that pin.

## Dependencies

- Common Meson runtime state and function helpers from `pinctrl-meson.h`.
- First-generation mux metadata from `pinctrl-meson8-pmx.h`.
- Linux regmap and pinmux APIs.

## Integration Points

- Meson8 and Meson8b SoC files set `.pmx_ops = &meson8_pmx_ops`.
- The implementation relies on every group carrying `struct meson8_pmx_data` through `group->data`.
- Function selector zero is treated as GPIO by convention, so SoC function arrays must keep GPIO first.
- The mux register range must be available as `pc->reg_mux` from the common DT parser.

## Risks

- The conflict-disable loop is O(groups * pins per group) and depends entirely on correct group pin arrays.
- GPIO detection depends on `is_gpio`; a GPIO group marked incorrectly could cause writes to an unrelated mux bit.
- The function-zero GPIO convention is implicit and not validated at runtime.
- Regmap update return values from conflict-disabling are ignored, while only the final enable write is returned.

## Test/Build Signals

- Build signal: this object exports `meson8_pmx_ops` for Meson8-family drivers.
- Runtime signal: selecting a non-GPIO function should clear overlapping mux bits before enabling the selected bit.
- GPIO signal: requesting a pin as GPIO should disable all alternate mux groups sharing the pin.
- Debug signal: `dev_dbg()` in `.set_mux` reports selected function and group names when dynamic debugging is enabled.
