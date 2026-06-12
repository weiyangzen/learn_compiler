# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sc7280-lpass-lpi.c

## Purpose

`pinctrl-sc7280-lpass-lpi.c` describes the SC7280 LPASS LPI pin controller variant. This is separate from the main SC7280 TLMM driver and targets low-power audio pins for SoundWire, DMIC, I2S, WSA SoundWire, and quad MI2S functions through the shared `pinctrl-lpass-lpi` core.

## Important APIs/Data Structures

- `enum lpass_lpi_functions` defines LPI mux IDs for audio-oriented functions plus GPIO and placeholder entries.
- `sc7280_lpi_pins[]` lists 15 LPI pins named `gpio0` through `gpio14`.
- Function group arrays map each audio function to one or more LPI GPIO groups.
- `sc7280_groups[]` uses `LPI_PINGROUP()` to describe each LPI GPIO, its optional slew offset, and up to four mux alternatives.
- `sc7280_functions[]` uses `LPI_FUNCTION()` to expose the function catalog to the LPI pinctrl core.
- `sc7280_lpi_data` is the `struct lpi_pinctrl_variant_data` passed through OF match data.
- `lpi_pinctrl_of_match[]` binds both `qcom,sc7280-lpass-lpi-pinctrl` and `qcom,sm8350-lpass-lpi-pinctrl` to the same variant data.

## Control Flow

The file uses `module_platform_driver(lpi_pinctrl_driver)`. On OF match, the platform core calls the shared `lpi_pinctrl_probe()` from `pinctrl-lpass-lpi.h`/its implementation, using match data that points to `sc7280_lpi_data`. Removal delegates to `lpi_pinctrl_remove()`. The file itself contains no custom probe logic beyond variant data declaration.

## Dependencies

- Linux GPIO, module, and platform-device headers.
- Shared Qualcomm LPASS LPI pinctrl implementation from `pinctrl-lpass-lpi.h`.
- Device-tree compatible strings `qcom,sc7280-lpass-lpi-pinctrl` and `qcom,sm8350-lpass-lpi-pinctrl`.
- LPASS LPI register semantics for mux and slew programming.

## Integration Points

- Audio subsystem and board device-tree nodes select LPI pin states for SoundWire, DMIC, I2S, WSA SoundWire, and MI2S use cases.
- The shared LPI core integrates with Linux pinctrl and GPIO handling for this smaller LPASS pin bank.
- `LPI_NO_SLEW` marks pins without slew-control offsets, avoiding invalid slew register programming.
- The same variant data is intentionally reused for SC7280 and SM8350 compatible strings.

## Risks

- Sharing SC7280 data with SM8350 assumes the exposed LPI pin layout and mux functions are compatible; divergent hardware would need separate variant data.
- Audio pins are highly function-specific. A wrong group membership can break board audio routing without affecting normal TLMM GPIO tests.
- `LPI_NO_SLEW` placement must match hardware. Treating a no-slew pin as slew-capable could program unrelated registers.
- Function enum names, `LPI_FUNCTION()` entries, and `LPI_PINGROUP()` mux alternatives must remain aligned with the shared LPI core's macro expectations.

## Test/Build Signals

- Build coverage comes from compiling the LPASS LPI pinctrl driver and this variant.
- Runtime checks include successful probe for both compatible strings, visible LPI groups/functions in pinctrl debugfs, GPIO operation where supported by the LPI core, and audio-path validation for SoundWire, DMIC, I2S, WSA SoundWire, and MI2S pin states.
- Static review should verify that the 15 pins match the group table and that each declared function has the expected group array.
