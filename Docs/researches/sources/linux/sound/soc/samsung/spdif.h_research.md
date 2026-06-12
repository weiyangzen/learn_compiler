# Research: sources/linux/sound/soc/samsung/spdif.h

## Purpose
This header defines the public Samsung S/PDIF sysclk source IDs used by machine drivers and the Samsung S/PDIF controller driver.

## Important APIs/data structures
The macros are `SND_SOC_SPDIF_INT_MCLK` and `SND_SOC_SPDIF_EXT_MCLK`. They select internal or external master clock mode in `spdif_set_sysclk`.

## Control flow
The header has no direct flow. Machine drivers pass these constants through `snd_soc_dai_set_sysclk`; `spdif.c` switches on the ID and updates the controller `CLKCON` external-MCLK bit.

## Dependencies
No external headers are included. Values must remain consistent with the `spdif_set_sysclk` logic in `spdif.c`.

## Integration points
`smdk_spdif.c` includes this header and uses `SND_SOC_SPDIF_INT_MCLK` after setting board clock rates.

## Risks
The API exposes only source selection, not validation of actual clock availability. Passing any non-internal ID selects external MCLK in the current implementation, so invalid IDs are not rejected.

## Test/build signals
Compilation of Samsung S/PDIF machine and controller drivers validates the header. Runtime validation is successful internal/external clock selection and correct S/PDIF sample-rate ratio calculation in `spdif_hw_params`.
