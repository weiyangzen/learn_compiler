# Research: sources/linux/sound/soc/mediatek/mt6797/mt6797-interconnection.h

## Purpose
This header defines MT6797 AFE interconnection input bit positions used by DAPM mixer controls across the memif, ADDA, and PCM DAI modules.

## Important APIs/Data Structures
- Macros `I_I2S0_CH1` through `I_I2S2_CH2` assign numeric input IDs for I2S, ADDA UL, DL memifs, PCM capture channels, and gain outputs.
- The values are used as shift arguments to `SOC_DAPM_SINGLE_AUTODISABLE()` controls targeting `AFE_CONN*` registers.

## Control Flow
No executable flow exists. DAPM controls generated from these macros write or clear specific AFE connection bits when routes are enabled or disabled.

## Dependencies
The macros must match MT6797 hardware interconnect bit positions and the `AFE_CONN*` register definitions in `mt6797-reg.h`.

## Integration Points
`mt6797-afe-pcm.c`, `mt6797-dai-adda.c`, and `mt6797-dai-pcm.c` include this header to build their mixer controls. The machine driver indirectly depends on these routes when FE/BE links are connected.

## Risks
- Incorrect bit numbers produce silent audio misrouting while the driver still compiles.
- The header does not encode output register compatibility; callers must pair each input bit with the correct `AFE_CONN*` register.

## Test/Build Signals
Compilation only confirms macro names. Functional validation requires route-by-route DAPM tests, checking that each mixer switch connects the expected source to the expected sink.
