# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson8-pmx.h

## Purpose

This header defines the first-generation Meson8 pinmux metadata format and table-construction macros used by Meson8-family SoC files.

## Important APIs/Data Structures

- `struct meson8_pmx_data` stores the mux register index, bit index, and whether a group is a GPIO placeholder.
- `PMX_DATA()` initializes one mux metadata record.
- `GROUP()` creates a `struct meson_pmx_group` for an alternate-function group with a compound literal `meson8_pmx_data`.
- `GPIO_GROUP()` creates a one-pin GPIO group whose mux metadata is marked as GPIO.
- `extern const struct pinmux_ops meson8_pmx_ops` exposes the implementation from `pinctrl-meson8-pmx.c`.

## Control Flow

- SoC files use `GROUP()` and `GPIO_GROUP()` while constructing their group tables.
- The common Meson core stores these groups opaquely.
- `pinctrl-meson8-pmx.c` casts `group->data` back to `struct meson8_pmx_data` when muxing or disabling groups.
- GPIO groups are skipped by mux programming because their `is_gpio` flag is true.

## Dependencies

- `struct meson_pmx_group` comes from `pinctrl-meson.h`, which must be included before or alongside this header in consumers.
- The macros depend on `ARRAY_SIZE()` and named `*_pins` arrays in each SoC file.
- The pinmux implementation depends on Linux pinmux operations.

## Integration Points

- Meson8 and Meson8b table files use this header to bind pin group names to first-generation mux bits.
- `GPIO_GROUP()` makes every pin individually visible as a GPIO group to the generic pinctrl core.
- The register and bit values passed to `GROUP()` must match the first register range mapped as `mux`.

## Risks

- The compound literal used for `.data` has static storage duration in file-scope initializers, but its type must match the selected pinmux ops.
- `GROUP()` assumes a `grp_pins` array exists; naming mismatches fail at build time.
- Positional `reg, bit` arguments are easy to transpose when adding groups.
- GPIO groups use dummy register/bit values, so any code that ignores `is_gpio` could program bit zero accidentally.

## Test/Build Signals

- Build signal: SoC files using these macros should fail quickly if a pin array is missing or the group name is misspelled.
- Link signal: consumers require `meson8_pmx_ops` from the companion C file.
- Runtime signal: GPIO groups should be enumerated but should not cause mux-enable writes.
