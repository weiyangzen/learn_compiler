# Research: sources/linux/drivers/pinctrl/realtek/pinctrl-rtd.h

## Purpose
This header defines the shared descriptor schema and construction macros for Realtek DHC pinctrl SoC data files. It also declares the shared probe entry point and PM operations exported by the Realtek core driver.

## Important APIs/Data Structures
- `NA`, `PADDRI_4_8`, and `PADDRI_2_4` are sentinel/selector constants used by descriptor tables and pinconf parsing.
- `struct rtd_pin_group_desc` describes a pin group name and pin list.
- `struct rtd_pin_func_desc` describes a mux function and the groups where it is available.
- `struct rtd_pin_mux_desc` and `struct rtd_pin_desc` describe per-pin mux register offsets, masks, and valid mux values.
- `struct rtd_pin_config_desc` describes generic electrical config bit locations for pull, drive, schmitt, power, input voltage, slew rate, and high-VIL options.
- `struct rtd_pin_sconfig_desc` describes special duty-cycle and P/N drive-strength bitfields.
- `struct rtd_pinctrl_desc` aggregates all SoC-specific pins, groups, functions, muxes, config descriptors, special configs, register lists, and optional PM ranges.
- Macros such as `RTK_PIN_MUX`, `RTK_PIN_CONFIG`, `RTK_PIN_CONFIG_V2`, `RTK_PIN_CONFIG_I2C`, `RTK_PIN_SCONFIG`, and `RTK_PIN_FUNC` reduce boilerplate in SoC tables.

## Control Flow
There is no runtime control flow in this header. SoC-specific files instantiate descriptor arrays with these structs/macros, then pass a completed `struct rtd_pinctrl_desc` to `rtd_pinctrl_probe()`.

## Dependencies
- Requires Linux pinctrl types such as `struct pinctrl_pin_desc` and platform-driver types to be visible to including C files.
- The descriptor layout is consumed by `pinctrl-rtd.c`.
- SoC data files depend on the macros' compound-literal arrays for mux function lists.

## Integration Points
- `rtd_pinctrl_probe()` is the common core entry point for Realtek SoC platform drivers.
- `realtek_pinctrl_pm_ops` lets SoC platform drivers use the shared suspend/resume save/restore implementation.
- Descriptor fields must align with the core driver's direct indexing and bitfield update logic.

## Risks
- There are no include guards in the checked header, so accidental multiple inclusion in one translation unit could cause redefinition problems.
- The `NA` sentinel is `0xffffffff`; all offset fields are unsigned, so callers must compare against `NA` rather than relying on negative values.
- `RTK_PIN_MUX` creates an unnamed compound literal for functions, so lifetime is static only when used in static initializers as intended.
- `struct rtd_pinctrl_desc` includes `lists` and `num_regs`, but the checked core file does not use them, suggesting stale or future-facing descriptor fields.
- The macro and custom-property spelling `STRENGH` is inconsistent with "strength", increasing the risk of typo propagation in code.

## Test/Build Signals
- Build signal: all Realtek SoC data files including this header should compile with the shared core and platform-driver declarations.
- Descriptor signal: SoC tables built with the macros should produce valid `name`, offset, mask, and function arrays consumed by `pinctrl-rtd.c`.
- Integration signal: SoC drivers should resolve `rtd_pinctrl_probe` and `realtek_pinctrl_pm_ops` at link time.
- Failure signals include duplicate-definition errors from repeated inclusion, sparse descriptor arrays that conflict with direct indexing, or unsupported sentinel handling in pinconf paths.
