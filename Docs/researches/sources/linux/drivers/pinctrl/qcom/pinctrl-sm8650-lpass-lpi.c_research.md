# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm8650-lpass-lpi.c

## Purpose
This file is the Qualcomm SM8650 LPASS LPI GPIO pinctrl data driver. It is closely related to the SM8550 LPASS LPI driver but adds QCA SoundWire clock/data functions and flags the variant as using same-register slew-rate handling. It binds to `qcom,sm8650-lpass-lpi-pinctrl` and delegates runtime work to the shared LPASS LPI pinctrl core.

## Important APIs and Data Structures
- `enum lpass_lpi_functions` lists mux IDs for DMIC, I2S0-I2S4, QCA SoundWire, Slimbus, RX/TX SoundWire, WSA/WSA2 SoundWire, external MCLK, GPIO, and placeholder mux entries.
- `sm8650_lpi_pins[]` declares 23 LPASS LPI pins named `gpio0` through `gpio22`.
- Function group arrays define valid pin placements. The common audio layout covers DMIC pairs, I2S buses, Slimbus, SoundWire TX/RX, WSA/WSA2, and external MCLK. SM8650 additionally maps `qca_swr_clk` to `gpio19` and `qca_swr_data` to `gpio20`.
- `sm8650_groups[]` uses `LPI_PINGROUP()` to assign each pin's mux alternatives and slew selector. Most pins with slew support use selector `11`; DMIC-style and some data-only pins use `LPI_NO_SLEW`.
- `sm8650_functions[]` publishes GPIO and audio functions to the LPI core.
- `sm8650_lpi_data` contains the variant arrays and sets `.flags = LPI_FLAG_SLEW_RATE_SAME_REG`, which tells the common driver how to program slew rate for this SoC.

## Control Flow
The `module_platform_driver()` macro registers `lpi_pinctrl_driver`. OF matching provides `sm8650_lpi_data` as match data for `qcom,sm8650-lpass-lpi-pinctrl`. Probe and remove are implemented by the shared `lpi_pinctrl_probe()` and `lpi_pinctrl_remove()` functions; this file only supplies the variant data they consume.

## Dependencies
The file depends on Linux GPIO, module, and platform-device headers plus `pinctrl-lpass-lpi.h`. It relies on the shared LPI pinctrl implementation for pin registration, GPIO behavior, mux programming, pin configuration, and special handling of `LPI_FLAG_SLEW_RATE_SAME_REG`.

## Integration Points
Device-tree nodes should use `qcom,sm8650-lpass-lpi-pinctrl`. Audio subsystems integrate through pinctrl states for DMIC microphones, I2S links, Slimbus, TX/RX SoundWire, WSA/WSA2 SoundWire, QCA SoundWire, and external MCLK outputs. All pins are also exposed for GPIO mode by the shared LPI GPIO layer.

## Risks
SM8650-specific risk centers on the added QCA SoundWire functions and same-register slew flag. If `.flags` is missing or wrong, the common driver may program slew rate through the wrong register layout. The repeated slew selector `11` must match hardware for many pins; incorrect values would degrade signal timing. As with other pinctrl tables, enum/function/group order must remain aligned so `LPI_MUX_*` values match `LPI_FUNCTION()` and `LPI_PINGROUP()` references.

## Test and Build Signals
Build checks should catch undefined LPI mux IDs, function/group array mismatches visible at compile time, and API drift in `struct lpi_pinctrl_variant_data`. Runtime validation should include probe on a matching SM8650 device tree, GPIO mode on representative pins, I2S/DMIC/SoundWire/Slimbus pin state selection, QCA SoundWire routing on GPIO19/20, and confirmation that slew-rate programming works with `LPI_FLAG_SLEW_RATE_SAME_REG`.
