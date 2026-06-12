# Research: sources/linux/include/dt-bindings/clock/tegra186-clock.h

## Purpose
Defines the stable device-tree clock ID namespace for NVIDIA Tegra186/T186. The IDs let DTS clock specifiers refer to BPMP-managed SoC clocks, external inputs, PLLs, peripheral gates, display/audio/camera/storage clocks, and synthetic clock endpoints without embedding raw firmware numbers in board files.

## Important APIs/Data Structures
The exported API is the `TEGRA186_CLK_*` macro set, ending with `TEGRA186_CLK_CLK_MAX`. Important groups include external inputs such as `TEGRA186_CLK_OSC`, audio clocks such as `TEGRA186_CLK_I2S*` and `TEGRA186_CLK_SYNC_*`, display clocks such as `TEGRA186_CLK_NVDISPLAY_*` and `TEGRA186_CLK_SOR*`, PLLs such as `TEGRA186_CLK_PLL*`, and NAFLL domains for major engines.

## Control Flow
There is no executable control flow. DTS files include this header, place a `TEGRA186_CLK_*` value in a clock specifier, and the Tegra clock/BPMP provider interprets the numeric ID when a consumer calls the common clock framework.

## Dependencies
The header has no includes and depends only on the C preprocessor. Semantically it depends on the Tegra186 clock provider and firmware ABI using the same numeric assignments.

## Integration Points
Integrated by Tegra186 device trees, clock provider bindings, and drivers that consume `clocks` and `clock-names` properties. The Doxygen groups in the header document the consumer-facing clock categories.

## Risks
The numeric values are ABI-like; renumbering breaks existing DTBs and firmware/provider lookup. Large gaps and hardware-specific aliases make manual additions error-prone. `CLK_MAX` must stay above all valid IDs, and external input IDs must match firmware expectations.

## Test/Build Signals
Build signals are DTS preprocessing success and absence of undefined `TEGRA186_CLK_*` symbols. Runtime signals are successful `clk_get()`/enable/rate operations for Tegra186 devices and provider errors when a DTB names an unsupported clock ID.
