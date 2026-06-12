# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-afe-common.h

## Purpose
This header centralizes MT8183 AFE identifiers, shared private state, rate-transform prototypes, and sub-DAI registration prototypes. It is the common contract between the MT8183 AFE core, clock helper, and DAI implementation files.

## Important APIs and data structures
The first enum assigns IDs for memory interfaces (`DL1`, `DL2`, `DL3`, `VUL12`, `VUL2`, `AWB`, `AWB2`, `MOD_DAI`, `HDMI`) followed by logical DAIs (`ADDA`, `PCM_1`, `PCM_2`, `I2S_0`, `I2S_1`, `I2S_2`, `I2S_3`, `I2S_5`, `TDM`, and hostless DAIs). The IRQ enum defines available IRQ indices, including IRQ 8 as hardware-bundled to TDM. `struct mt8183_afe_private` stores the clock array, runtime-PM register-control bypass flag, per-DAI private pointers, MTKAIF calibration/DMIC state, and MCLK rates. Public functions include rate transforms, I2S clock sharing, and each DAI registration callback.

## Control flow
There is no executable flow here. The AFE core allocates `struct mt8183_afe_private`, each DAI registration file stores private per-DAI state in `dai_priv[]`, machine drivers can request I2S sharing through `mt8183_dai_i2s_set_share()`, and common FE code calls the rate-transform functions through `afe->memif_fs` and `afe->irq_fs`.

## Dependencies
The header includes ASoC types, Linux list and regmap declarations, and `../common/mtk-base-afe.h`. It forward-declares `struct clk` so the private clock pointer can be referenced without including clock headers.

## Integration points
Every listed MT8183 platform/DAI file includes this header. The Makefile aggregate relies on all registration functions declared here being implemented in the corresponding DAI source files. Machine drivers include it for I2S sharing and AFE names.

## Risks
Enum values are ABI-like within the driver: they index `dai_priv[]`, `memif_data[]`, DAI IDs, and IRQ tables. Reordering can silently misroute streams or clocks. `dai_priv[]` is a `void *` array, so each DAI file must cast the right entry type by ID.

## Test and build signals
Build signals include all MT8183 source files agreeing on enum names and function prototypes. Runtime signals include successful AFE probe through all DAI registration callbacks and correct rate/IRQ programming for memif and logical DAI IDs.
