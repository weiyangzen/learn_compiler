# Research: sources/linux/sound/soc/tegra/tegra210_ope.h

## Purpose
This header defines Tegra210 OPE register offsets, private OPE state, and a reusable ALSA bytes-control helper used by PEQ and MBDRC parameter controls.

## Important APIs/Data Structures
The register map includes RX and TX XBAR-facing status/interrupt/CIF registers plus global OPE enable, reset, clock-gate, status, interrupt status, and data-direction registers.

`struct tegra210_ope` stores the main OPE regmap, child PEQ and MBDRC regmaps, PEQ biquad gain/shift save buffers, and the cached `data_dir` control value. `struct tegra_soc_bytes` extends `struct soc_bytes` with a `shift` field used as an AHUB RAM offset.

`TEGRA_SOC_BYTES_EXT()` constructs extended ALSA mixer controls with custom get/put/info handlers and a compound private value.

## Control Flow
The header has no executable flow. It influences PEQ and MBDRC control flow by encoding RAM offsets in `tegra_soc_bytes.shift`, letting byte controls share common get/put signatures while targeting different RAM windows.

## Dependencies
The file includes `linux/regmap.h`, `sound/soc.h`, and `tegra210_peq.h` because `struct tegra210_ope` sizes PEQ save buffers using PEQ constants. This creates a direct header dependency from OPE to PEQ.

## Integration Points
The OPE C file uses this header for regmap access and data-direction control. PEQ and MBDRC use the `TEGRA_SOC_BYTES_EXT()` helper for large coefficient/parameter ALSA controls.

## Risks
The control macro embeds a compound literal address in `private_value`; this is a known kernel pattern for static control definitions, but it is sensitive to storage duration and type casting assumptions. OPE state includes PEQ-specific save buffers, so changing PEQ parameter sizes changes the OPE struct layout.

## Test/Build Signals
Compile checks should cover all three users: OPE, PEQ, and MBDRC. Control enumeration tests should confirm byte-control private data preserves `base`, `num_regs`, `mask`, and `shift` as intended.
