# Research: sources/linux/sound/soc/mediatek/mt8365/mt8365-afe-common.h

## Purpose

This header is the shared MT8365 AFE contract. It defines platform DAI IDs, IRQ IDs, top clock-gate IDs, clock IDs, sample-rate encodings, DAI private structures, channel-merge and ASRC support structures, global private driver state, inline timing helper tables, and cross-file function prototypes.

## Important APIs/Data Structures

- The memif/backend enum defines FE memory interfaces (`DL1`, `DL2`, `TDM_OUT`, `AWB`, `VUL`, `VUL2`, `VUL3`, `TDM_IN`) followed by backend/virtual IO IDs such as I2S, PCM1, DMIC, INT ADDA, GASRC, TDM ASRC, and HW gain.
- `MT8365_AFE_IRQ*`, `MT8365_TOP_CG_*`, `MT8365_CLK_*`, and `MT8365_AFE_APLL*` enums define indices used by IRQ tables, clock arrays, reference counts, and APLL helpers.
- `struct mt8365_fe_dai_data` tracks SRAM use and SRAM DMA address/size per FE.
- `struct mt8365_be_dai_data` tracks per-stream backend prepared state and format mode.
- `struct mt8365_control_data`, `struct mt8365_cm_ctrl_reg`, `struct mt8365_gasrc_data`, and `struct mt8365_gasrc_ctrl_reg` support channel merge, loopback, and ASRC behavior.
- `struct mt8365_afe_private` is the platform-private state block: clocks, regmaps, FE/BE data, control data, ASRC data, reference counts, SRAM mapping, locks, optional debugfs dentries, TDM/CM state, and DAI private pointers.
- `rx_frequency_palette()`, `AutoRstThHi()`, and `AutoRstThLo()` map sample-rate enum values to hardware tuning constants.

## Control Flow

The header does not execute runtime control flow. It shapes control flow by providing IDs and state fields used by the MT8365 PCM probe, DAI registration callbacks, stream startup/prepare/shutdown paths, clock helpers, and sample-rate validation helpers.

## Dependencies

It includes Linux clock, list, and regmap headers, ALSA SoC and asound headers, the common MediaTek base AFE header, and MT8365 register definitions. Function prototypes depend on implementation files in the MT8365 platform driver and on common MediaTek AFE infrastructure.

## Integration Points

- `mt8365-afe-pcm.c` owns the central `struct mt8365_afe_private` allocation and initializes most arrays and callbacks described here.
- `mt8365-afe-clk.c` consumes clock/top-CG/APLL enums and private reference-count fields.
- `mt8365-dai-adda.c` uses backend prepared state, INT ADDA IDs, and shared ADDA-on prototypes.
- `mt8365-dai-dmic.c` uses DMIC IDs, private DAI storage, top CG IDs, and ADDA-on prototypes.
- I2S, PCM, and TDM DAI files in the same build are expected to consume the exported registration and I2S helper prototypes.

## Risks

- Enum ordering is ABI-like inside the driver: arrays such as `clocks[]`, `top_cg_ref_cnt[]`, `fe_data[]`, `be_data[]`, and `dai_priv[]` depend on stable IDs.
- Several arrays are sized by backend-end values, so adding a DAI ID requires checking every indexed array and registration path.
- Inline sample-rate helper functions return zero for unsupported values; callers must distinguish valid hardware zero values from fallback failure where applicable.
- `MT8365_CM_UPDATA_CNT_SET` appears to encode a hardware update-count set size; channel-merge callers must stay within that implied channel-pair capacity.

## Test/Build Signals

- Build failures will reveal missing prototypes or enum references across the MT8365 object files.
- Runtime probe validates that private state layout works with clock initialization and DAI registration.
- Stream tests for each FE/BE path validate ID ordering, SRAM/BE state indexing, and DAI private pointer use.
- Suspend/resume and concurrent stream tests are important because reference-count and prepared-state fields are shared across DAIs.
