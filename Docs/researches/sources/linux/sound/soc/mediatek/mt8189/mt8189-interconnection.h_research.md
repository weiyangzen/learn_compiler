# Research: sources/linux/sound/soc/mediatek/mt8189/mt8189-interconnection.h

## Purpose

`mt8189-interconnection.h` defines symbolic input-offset constants for MT8189 AFE interconnection registers. The DAI implementation files use these constants with `SOC_DAPM_SINGLE_AUTODISABLE()` controls to select which internal producer feeds a specific mixer/output register bit.

## Important APIs/Data Structures

This header has no functions or data structures. Its public API is a set of `#define` constants grouped by hardware input-number ranges:

- Direct low-number inputs: CONNSYS I2S, hardware gain outputs, STF, ADDA UL channels, UL proximity channels, and DMIC channels.
- `I_32_OFFSET` group: DL0 through DL8 and `DL_24CH` channel constants normalized by subtracting 32.
- `I_64_OFFSET` group: DL23, DL24, and DL25 channels normalized by subtracting 64.
- `I_128_OFFSET` group: PCM capture and I2S input channels normalized by subtracting 128.
- `I_192_OFFSET` group: hardware SRC output channels normalized by subtracting 192.

The constants are intended to be bit positions within a specific `AFE_CONNxxx_y` register bank rather than full global IDs.

## Control Flow

There is no runtime control flow in the header. Its compile-time role is to substitute symbolic channel names into mixer-control definitions in the ADDA, I2S, PCM, and memif code.

## Dependencies

The header is guarded by `_MT8189_INTERCONNECTION_H_` and has no include dependencies of its own. It depends conceptually on the MT8189 AFE interconnect register layout: each consumer file must pair a constant from this header with the correct `AFE_CONN...` register macro from the MT8189 register definitions.

## Integration Points

`mt8189-afe-pcm.c`, `mt8189-dai-adda.c`, `mt8189-dai-i2s.c`, `mt8189-dai-pcm.c`, and `mt8189-dai-tdm.c` include this header. The constants connect FE memifs such as `DL0`, `DL_24CH`, `DL24`, capture sources such as `ADDA_UL_CH1`, `PCM_0_CAP_CH1`, and backend sources such as `I2SIN1_CH1` into DAPM mixers. It is one of the key glue headers between the static DAPM graph and the AFE interconnect hardware bit layout.

## Risks

- The offset normalization makes constants context-sensitive. A constant such as `I_DL0_CH1` is zero after subtracting `I_32_OFFSET`, which is correct only when used with the matching connection register bank.
- There is no type safety or range validation; using an input constant with the wrong `AFE_CONN` register compiles and creates a silent routing bug.
- The numeric values are manually maintained and sparse; adding new sources requires verifying the hardware global input number and the corresponding register bank offset.
- Because this file has no comments tying each group to specific `AFE_CONN` banks, future users must infer correct usage from existing DAI mixer definitions.

## Test/Build Signals

Build coverage is simply successful preprocessing and compilation of the DAI files that include this header. Runtime validation requires route-level audio tests: enabling each DAPM mixer source should produce the expected channel at ADDA, I2S, PCM, or TDM outputs. Mixer-control enumeration through ALSA should expose controls with the expected names, and route tracing should show the intended source widgets becoming active.
