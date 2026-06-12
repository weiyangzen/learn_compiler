# Research: sources/linux/sound/soc/codecs/adau-utils.h

## Purpose
This header declares the shared ADAU PLL configuration helper used by ADAU codec drivers.

## Important APIs/data structures
The only API is `adau_calc_pll_cfg(unsigned int freq_in, unsigned int freq_out, uint8_t regs[5])`. The caller supplies input/output frequencies and receives five register bytes in the provided array.

## Control flow
There is no runtime control flow in the header. It exposes the helper implemented in `adau-utils.c` to codec drivers at compile time.

## Dependencies
The prototype uses `uint8_t`; consumers include the header in contexts where fixed-width integer types are already available through kernel headers. The include guard name is `SOUND_SOC_CODECS_ADAU_PLL_H`.

## Integration points
`adau1372.c` and `adau1373.c` include this header to calculate PLL register programming. The helper is exported from `adau-utils.c`, so modular codec drivers can link against it.

## Risks
The header is minimal and does not document units or validation rules, so callers must know that frequencies are in Hz and that the implementation rejects unsupported ratios. The fixed five-byte output array is a hardware contract shared by current users.

## Test/build signals
Successful compilation and linking of ADAU codec drivers that call `adau_calc_pll_cfg()` is the main signal. Runtime validation is covered by users' PLL setup paths and lock/status checks.
