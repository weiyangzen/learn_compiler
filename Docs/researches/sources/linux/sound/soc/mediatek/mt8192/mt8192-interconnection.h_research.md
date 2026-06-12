# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-interconnection.h

## Purpose

This header defines MT8192 AFE interconnection input-port numbers used by DAPM mixer controls across the memif, ADDA, I2S, PCM, and TDM source files. It gives symbolic names to hardware connection matrix inputs.

## Important APIs/Data Structures

The file is a macro-only register-contract header. It defines low-numbered inputs such as `I_I2S0_CH1`, `I_ADDA_UL_CH1`, `I_DL1_CH1`, `I_PCM_1_CAP_CH1`, `I_GAIN1_OUT_CH1`, and `I_I2S2_CH4`. It also defines `I_32_OFFSET` and then encodes higher input ports as values relative to that offset, including `I_CONNSYS_I2S_CH1`, `I_SRC_1_OUT_CH1`, `I_DL4_CH1`, `I_DL9_CH2`, `I_I2S6_CH1`, and `I_I2S8_CH2`.

## Control Flow

There is no executable flow. The constants are consumed by `SOC_DAPM_SINGLE_AUTODISABLE()` controls, where each constant identifies the bit position or connection selector used to route one source channel into one output/mixer register.

## Dependencies

The header is self-contained aside from include guards. Its users depend on matching register definitions from the MT8192 register header because a given `I_*` value is meaningful only in the context of the corresponding `AFE_CONN*` register used by each DAPM control.

## Integration Points

`mt8192-afe-pcm.c`, `mt8192-dai-adda.c`, `mt8192-dai-i2s.c`, `mt8192-dai-pcm.c`, and `mt8192-dai-tdm.c` use these constants to build DAPM route controls. The macros bridge named ALSA route endpoints such as `DL1_CH1`, `ADDA_UL_CH2`, `CONNSYS_I2S_CH1`, and `SRC_1_OUT_CH2` to hardware interconnect bit positions.

## Risks

A wrong constant routes audio from the wrong source or fails to connect a path despite DAPM showing the route. The split between direct values and values relative to `I_32_OFFSET` requires careful pairing with `_1` connection registers. The header does not encode which `AFE_CONN*` register each input belongs to, so correctness depends on every caller pairing the macro with the right register.

## Test/Build Signals

Compilation only validates macro names. Runtime validation requires route-level audio tests: playback memifs into ADDA/I2S/PCM/TDM outputs, capture paths from ADDA/I2S/CONNSYS/PCM into UL memifs, and mixer toggles that prove each channel maps to the expected hardware source.
