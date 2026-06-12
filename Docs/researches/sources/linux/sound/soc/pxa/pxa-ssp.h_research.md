# Research: sources/linux/sound/soc/pxa/pxa-ssp.h

## Purpose
This header declares public SSP clock source and divider constants for PXA ASoC machine drivers and the SSP DAI implementation.

## Important APIs/data structures
It defines clock sources `PXA_SSP_CLK_PLL`, `PXA_SSP_CLK_EXT`, `PXA_SSP_CLK_NET`, `PXA_SSP_CLK_AUDIO`, `PXA_SSP_CLK_NET_PLL`, divider selectors `PXA_SSP_AUDIO_DIV_ACDS`, `PXA_SSP_AUDIO_DIV_SCDB`, `PXA_SSP_DIV_SCR`, divider values, SCDB bypass values, and `PXA_SSP_PLL_OUT`.

## Control flow
The header has no executable flow. Constants are consumed by `set_sysclk` and machine-driver clock configuration.

## Dependencies
It is standalone and protected by `_PXA_SSP_H`.

## Integration points
`pxa-ssp.c` implements behavior for these clock IDs. External machine drivers may include this header to request PLL, external, network, or audio clocking.

## Risks
The header exposes constants without describing hardware-generation limitations; callers must know which PXA SSP type supports each clock path.

## Test/build signals
Compile-time validation is successful inclusion by SSP users. Runtime validation is correct behavior of `snd_soc_dai_set_sysclk()` calls using these IDs.
