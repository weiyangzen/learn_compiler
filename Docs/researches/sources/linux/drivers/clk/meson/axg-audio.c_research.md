# Research: sources/linux/drivers/clk/meson/axg-audio.c

## Purpose
This file implements the AXG/G12A/SM1 audio clock controller. It describes a very large clock tree for master clocks, sample clocks, TDM routing, SPDIF/PDM clocks, pad routing, and variant-specific extras, then registers the selected variant at probe time.

## Important APIs/data structures
- Macro families such as `AUD_GATE`, `AUD_MUX`, `AUD_DIV`, `AUD_SCLK_DIV`, `AUD_TRIPHASE`, and `AUD_TDM_PAD_CTRL` compactly define regmap-backed audio clock building blocks.
- Variant clock arrays `axg_audio_hw_clks[]`, `g12a_audio_hw_clks[]`, and `sm1_audio_hw_clks[]` export sparse per-SoC clock ID tables.
- `struct audioclk_data` packages the chosen hardware-clock table, optional auxiliary reset driver name, and variant register-space limit.
- `axg_audio_clkc_probe()` contains the actual runtime logic for mapping registers, enabling the peripheral clock, resetting the device, registering clocks, installing the OF provider, and optionally spawning an auxiliary reset device.

## Control flow
- Probe selects the variant from OF match data, maps the MMIO resource, builds a regmap with the variant's `max_register`, and acquires the mandatory `"pclk"` input in enabled form.
- It issues `device_reset()` before registering clocks, then iterates through the sparse hardware-clock table, skipping null entries and devm-registering each real `clk_hw`.
- After provider registration, G12A and SM1 variants optionally create an auxiliary reset device using the `rst_drvname` string.
- The clock graph itself is declarative but layered: master clocks feed sample clocks, which feed TDM routing, pad outputs, and protocol-specific clocks such as SPDIF and PDM.

## Dependencies
- Auxiliary bus, CCF, regmap, reset framework, Meson regmap helpers, phase helpers, sample-clock divider helpers, and AXG audio DT clock bindings.

## Integration points
- Supplies audio subsystem clocks to AXG, G12A, and SM1 audio blocks through one driver with variant-specific export tables.
- Relies on external firmware-named inputs such as `"pclk"`, `"mst_in*"`, `"slv_sclk*"`, and `"slv_lrclk*"`.
- Auxiliary reset-device creation shows direct integration with a separate reset implementation for some variants.

## Risks
- Variant complexity is high: the file shares many clocks across AXG/G12A/SM1 but swaps arrays, register offsets, and top-level clock behavior, making regression risk substantial.
- Sparse clock arrays and dynamically populated input clocks reduce duplication but make missing entries harder to spot.
- The driver assumes `device_reset()` and `pclk` acquisition succeed before registration; failures stop the whole audio clock provider.

## Test/build signals
- The probe path is explicit and relatively strict, so runtime validation starts with reset success and successful registration of every non-null clock.
- Variant match data for `"amlogic,axg-audio-clkc"`, `"amlogic,g12a-audio-clkc"`, and `"amlogic,sm1-audio-clkc"` is the core integration contract.
- No local self-tests are present; audio subsystem bring-up is the practical end-to-end test signal.
