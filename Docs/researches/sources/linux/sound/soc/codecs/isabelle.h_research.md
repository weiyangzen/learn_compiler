# Research: sources/linux/sound/soc/codecs/isabelle.h

## Purpose
`isabelle.h` provides the register map and key bit definitions for the TI Isabelle codec driver. It centralizes register addresses for power, interrupts, PLL, interfaces, TX/RX processing, microphone bias/gain, DACs, output drivers, handsfree blocks, PDM output, and format/rate control fields.

## Important APIs and Data Structures
- Register macros from `ISABELLE_PWR_CFG_REG` through `ISABELLE_HF_NG_CFG2_REG` define the addresses used by regmap and ASoC controls in `isabelle.c`.
- `ISABELLE_CHIP_EN` controls chip power through `ISABELLE_PWR_EN_REG`.
- DAI format constants include `ISABELLE_AIF_FMT_MASK`, `ISABELLE_I2S_MODE`, `ISABELLE_LEFT_J_MODE`, `ISABELLE_PDM_MODE`, `ISABELLE_AIF_LENGTH_MASK`, `ISABELLE_AIF_LENGTH_20`, `ISABELLE_AIF_LENGTH_32`, and `ISABELLE_AIF_MS`.
- Sample-rate constants encode 8, 11.025, 12, 16, 22.05, 24, 32, 44.1, and 48 kHz settings for `ISABELLE_FS_RATE_CFG_REG`.
- `ISABELLE_MAX_REGISTER` bounds the regmap.

## Control Flow
The header has no runtime flow. `isabelle.c` uses these constants during static control/widget construction and in runtime callbacks for bias, `hw_params`, DAI format setup, and mute/routing writes.

## Dependencies
The header includes `<linux/bitops.h>` for `BIT()`. Its contents depend on the hardware register layout and on the companion C driver's convention of 8-bit register and value widths.

## Integration Points
This header is the integration layer between symbolic ASoC code and Isabelle hardware addresses. Mixer controls and DAPM widgets in `isabelle.c` reference the register macros directly, so any DTS/machine-driver integration that uses pin or control names indirectly depends on these definitions being correct.

## Risks
The format mode values are small field values, not fully shifted/masked bit patterns in every case; callers must combine them only through the masks shown in `isabelle.c`. The maximum register is 0xff while listed functional registers stop at 0x63, so regmap range alone does not document actual supported addresses. Address mistakes here would compile cleanly but misroute audio or power blocks at runtime.

## Test and Build Signals
Successful compilation of `isabelle.c` is the primary build check. Runtime register writes during `hw_params`, `set_fmt`, and bias changes should hit the addresses defined here, especially `ISABELLE_FS_RATE_CFG_REG`, `ISABELLE_INTF_CFG_REG`, and `ISABELLE_PWR_EN_REG`.
