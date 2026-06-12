# Research: sources/linux/sound/soc/pxa/mmp-sspa.h

## Purpose
This header defines MMP SSPA register offsets, control/serial-port bit masks, sample-size values, and clock IDs used by `mmp-sspa.c`.

## Important APIs/data structures
Definitions include `SSPA_D`, `SSPA_CTL`, `SSPA_SP`, FIFO registers, `SSPA_CTL_X*` word/sample/frame fields, `SSPA_SP_*` enable/reset/clock polarity fields, clock sources `MMP_SSPA_CLK_PLL`, `MMP_SSPA_CLK_VCXO`, `MMP_SSPA_CLK_AUDIO`, and PLL IDs `MMP_SYSCLK`/`MMP_SSPA_CLK`.

## Control flow
The header has no runtime flow. Its macros are used by set_fmt, hw_params, open, trigger, and probe logic in the SSPA driver.

## Dependencies
The header is standalone aside from kernel integer macro assumptions and inclusion by C files that know how to access MMIO.

## Integration points
`mmp-sspa.c` includes this header for all register programming and public clock ID constants consumed by machine drivers.

## Risks
The register fields are raw masks/shifts with no bounds checking, so callers must pass valid bit values. Some documented sample sizes are defined even though the C driver only supports a subset.

## Test/build signals
Compile-time validation is successful inclusion by the SSPA driver. Runtime signals are indirect through correct SSPA register writes and clock API use.
