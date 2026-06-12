# Research: sources/linux/sound/soc/mediatek/mt7986/mt7986-afe-common.h

## Purpose
This header defines MT7986 AFE memif IDs, logical DAI IDs, IRQ IDs, private platform storage, rate-transform API, and sub-DAI registration API.

## Important APIs/Data Structures
- The DAI enum includes `MT7986_MEMIF_DL1`, `MT7986_MEMIF_VUL12`, `MT7986_DAI_ETDM`, and `MT7986_DAI_NUM`.
- The IRQ enum defines three MCU IRQ slots.
- `struct mt7986_afe_private` stores bulk clocks, clock count, a `pm_runtime_bypass_reg_ctl` flag used during regmap initialization, and a `dai_priv[]` array for DAI-specific state.
- `mt7986_afe_rate_transform()` converts PCM rates to hardware FS codes.
- `mt7986_dai_etdm_register()` appends the eTDM DAI resources to the AFE sub-DAI list.

## Control Flow
The platform probe allocates this private structure, initializes bulk clocks, toggles `pm_runtime_bypass_reg_ctl` while regmap defaults are read from hardware, and registers eTDM plus memif DAIs. The eTDM `set_fmt` path stores per-DAI private format state in `dai_priv`.

## Dependencies
The header includes ALSA SoC, clock, list, regmap, and common `mtk-base-afe.h`. Its IDs must align with memif tables in `mt7986-afe-pcm.c` and DAI IDs in `mt7986-dai-etdm.c`.

## Integration Points
This is the shared local ABI between the MT7986 platform and eTDM DAI modules. Machine drivers reference names created from these IDs rather than including this header directly for behavior.

## Risks
- `dai_priv` size is tied to `MT7986_DAI_NUM`; adding more DAIs requires enum and allocation users to stay aligned.
- `pm_runtime_bypass_reg_ctl` changes suspend/resume register behavior and must only be true during early regmap setup.

## Test/Build Signals
Build validates prototypes. Runtime card registration and eTDM format negotiation validate enum/table alignment and `dai_priv` usage.
