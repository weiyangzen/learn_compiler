# Research: sources/linux/sound/soc/codecs/tscs42xx.h

## Purpose
This header is the register-definition layer for the Tempo Semiconductor TSCS42xx ALSA SoC codec family. It gives codec driver code symbolic names for register addresses, bit offsets, bit masks, field values, and shifted register values, covering analog volume controls, audio-interface setup, sample-rate conversion, power management, digital microphone control, audio effects, coefficient RAM access, PLL configuration, device ID/reset, and DAC multi-band compressor registers.

## Important APIs/Data Structures
- `enum { TSCS42XX_PLL_SRC_XTAL, TSCS42XX_PLL_SRC_MCLK1, TSCS42XX_PLL_SRC_MCLK2, TSCS42XX_PLL_SRC_CNT }` names the supported PLL reference sources.
- `R_*` macros map logical codec registers to raw 8-bit register addresses, such as headphone/speaker/DAC/ADC volume registers, `R_AIC1`, `R_AIC2`, converter control/status registers, power registers, PLL registers, reset, device ID, coefficient RAM, and DAC MBC registers.
- `RM(m, b)` and `RV(v, b)` are the central helpers for producing shifted register masks and shifted register values.
- `FB_*` macros describe field bit offsets; `FM_*` macros describe unshifted field masks; `FV_*` macros describe unshifted semantic values; `RM_*` and `RV_*` macros compose those into values suitable for register update/write calls.
- Volume-related fields encode endpoint ranges and mutes for headphone, speaker, DAC, ADC, and input gain.
- `R_AIC1`, `R_AIC2`, `R_ADCSR`, and `R_DACSR` definitions cover DAI format, word length, master/slave behavior, BCLK/LRCLK polarity, and ADC/DAC base-rate/multiple selections.
- `R_PWRM1`, `R_PWRM2`, `R_CONFIG0`, `R_CONFIG1`, `R_DMICCTL`, `R_CLECTL`, `R_FXCTL`, and DAC MBC register groups expose power, digital mic, EQ, compressor, limiter, expander, and effects controls.
- `R_PLLCTL9` through `R_PLLCTL1C`, `R_PLLCTL0`, `R_PLLREFSEL`, and `R_TIMEBASE` describe two PLLs, their dividers, lock bits, reference selection, power-down bits, and timebase divider.

## Control Flow
The file has no executable control flow. Its operational flow is macro composition: driver code chooses a register address (`R_*`), selects a field mask (`RM_*`) and value (`RV_*`), and passes those constants to lower-level register I/O helpers such as bulk writes, single writes, or update-bits calls. The naming convention is hierarchical: each register block lists field offsets, unshifted masks, optional named values, shifted masks, and shifted values.

## Dependencies
This header has no include dependencies inside the file and depends only on the C preprocessor. It is intended to be included by a TSCS42xx codec implementation that supplies Linux/ASoC register I/O and uses these constants with regmap or `snd_soc_component_*` helpers. Because it uses plain macros rather than typed helpers, consumers must supply correct integer widths and avoid passing side-effect expressions to the macro helpers.

## Integration Points
- Codec implementations use the address macros to build regmap defaults, readable/writable/volatile maps, DAPM widgets, ALSA controls, PLL configuration code, stream setup code, and reset/device-ID handling.
- The PLL source enum is the likely contract between machine-driver clock configuration and codec PLL programming.
- The audio-interface macros integrate with ALSA DAI callbacks that translate `SND_SOC_DAIFMT_*`, sample width, and sample rate into `R_AIC1`, `R_AIC2`, `R_ADCSR`, and `R_DACSR` fields.
- The coefficient RAM and DAC MBC register definitions support user-visible EQ/effects coefficient programming and dynamics processing controls.

## Risks
- `RV_ADCSR_ABR_` references `FV_ADCSR_ABR_`, which is not defined in this header; any consumer that uses that macro will fail to compile.
- The include guard is named `__WOOKIE_H__`, which does not match the file name and increases the chance of accidental guard collision or confusion during maintenance.
- The `RM` and `RV` helpers do not parenthesize the whole expression result, so composition with surrounding operators requires care.
- The macros are untyped and do not enforce that values fit their field masks; incorrect `FV_*` or direct values can silently spill into neighboring bits when shifted.
- Some fields list masks without semantic `FV_*` values, so drivers may need to write raw values and duplicate datasheet knowledge.
- Power-control naming includes active-low semantics such as `DIGENB`, where `ENABLE` maps to zero and `DISABLE` maps to one; careless use can invert hardware state.

## Test/Build Signals
Build coverage should include at least one consumer that expands each macro family, especially the sample-rate and PLL macros, to catch undefined symbols like `RV_ADCSR_ABR_`. Static checks can verify that shifted masks remain within 8-bit register values. Runtime validation belongs in the including codec driver: successful reset/device-ID reads, correct DAI format negotiation, PLL lock status, mute/volume controls, and coefficient RAM writes are the observable signals that these register definitions match the hardware.
