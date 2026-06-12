# Research: sources/linux/sound/soc/tegra/tegra210_ope.c

## Purpose
This file implements the Tegra210 OPE ASoC platform driver and acts as the container for two OPE sub-blocks: PEQ and MBDRC. It registers OPE DAIs/routes/controls, initializes three regmaps, configures CIFs, and coordinates runtime PM cache state for OPE, PEQ, and MBDRC.

## Important APIs/Data Structures
The platform driver matches `"nvidia,tegra210-ope"` and registers `tegra210_ope_cmpnt` with `OPE-RX-CIF` and `OPE-TX-CIF` DAIs. `struct tegra210_ope` is defined in the header and stores the OPE, PEQ, and MBDRC regmaps plus PEQ save buffers and data-flow direction.

`tegra210_ope_set_audio_cif()` validates channel count and PCM format, then delegates CIF packing to `tegra_set_cif()`. `tegra210_ope_component_probe()` initializes PEQ and MBDRC component controls and explicitly binds the component regmap back to the OPE regmap.

The only OPE-specific control is `Data Flow Direction`, selecting MBDRC-to-PEQ or PEQ-to-MBDRC order through `TEGRA210_OPE_DIR` state.

## Control Flow
Probe allocates state, maps the main OPE resource, creates the OPE regmap, enables cache-only mode, initializes PEQ and MBDRC child regmaps, registers the component/DAIs, and enables runtime PM.

During stream setup on the TX DAI, `tegra210_ope_hw_params()` configures both RX and TX CIF registers and then calls `tegra210_mbdrc_hw_params()` so active MBDRC coefficient RAM is ready for the stream.

Runtime suspend saves PEQ coefficient RAM, places all three regmaps in cache-only mode, and marks them dirty. Runtime resume disables cache-only mode, syncs all three regmaps, and restores PEQ RAM.

## Dependencies
The driver depends on Linux platform, regmap, runtime PM, and ALSA SoC APIs. It directly includes `tegra210_peq.h`, `tegra210_mbdrc.h`, `tegra210_ope.h`, and `tegra_cif.h`.

## Integration Points
OPE integrates with the AHUB/XBAR through DAPM route names that connect `XBAR-TX` to OPE RX and OPE TX back to `XBAR-RX`. It also acts as the parent device for PEQ and MBDRC DT child resources and exposes their ALSA controls on a single ASoC component.

## Risks
`tegra210_ope_put_data_dir()` updates only the cached `ope->data_dir`; it does not write `TEGRA210_OPE_DIR`, so the hardware direction may not change unless another path syncs it. CIF setup rejects mono because `channels < 2` returns `-EINVAL`, despite the DAI descriptors advertising `channels_min = 1`. Runtime suspend saves PEQ RAM but not MBDRC coefficient RAM.

## Test/Build Signals
Build coverage should compile OPE together with PEQ and MBDRC. Runtime validation should cover missing child DT nodes, OPE registration with both sub-blocks, data-direction control behavior against the hardware register, mono stream rejection versus DAI capabilities, and suspend/resume preserving PEQ and OPE state.
