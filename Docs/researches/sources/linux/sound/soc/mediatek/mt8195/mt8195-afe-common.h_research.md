# Research: sources/linux/sound/soc/mediatek/mt8195/mt8195-afe-common.h

## Purpose

`mt8195-afe-common.h` defines the shared MT8195 AFE driver contract: DAI and memory-interface IDs, top clock-gate IDs, IRQ IDs, ETDM control bit indexes, MTKAIF MISO indexes, private per-driver state, small private parameter structures, DAI registration prototypes, and a helper macro for SoC mixer controls.

## Important APIs/Data Structures

- The first enum lays out the MT8195 DAI namespace: downlink memifs, uplink memifs, I/O blocks, ETDM inputs/outputs, PCM, UL source blocks, and count constants such as `MT8195_AFE_MEMIF_NUM`, `MT8195_AFE_IO_NUM`, and `MT8195_DAI_NUM`.
- `MT8195_TOP_CG_*` IDs name top-level timing clock gates for A1SYS, A2SYS, and 26 MHz timing.
- `MT8195_AFE_IRQ_*` IDs enumerate supported AFE IRQ channels and size `irq_priv`.
- ETDM bit-index constants name 1x and nx enable bits used by ETDM register programming.
- `struct mtk_dai_memif_irq_priv` carries per-IRQ ASYS timing selection.
- `struct mtkaif_param` stores calibration success, chosen MISO phases, phase cycles, DMIC state, and ADDA6-only state.
- `struct mt8195_afe_private` is the platform-private state hung off `mtk_base_afe`, including clocks, audsys clock lookups, topckgen regmap, runtime-PM bypass, optional debugfs entries, AFE/top-CG reference counts, locks, IRQ private data, MTKAIF state, and per-DAI private pointers.
- Registration prototypes expose `mt8195_dai_adda_register()`, `mt8195_dai_etdm_register()`, and `mt8195_dai_pcm_register()`.
- `MT8195_SOC_ENUM_EXT()` builds an extended mixer control using an enum and explicit get/put handlers.

## Control Flow

The header has no standalone runtime flow. It organizes runtime flow by giving probe code a single private-state layout and by making DAI, IRQ, and top-CG IDs stable indexes into arrays. Platform initialization fills `mt8195_afe_private`; DAI registration functions attach per-DAI state into `dai_priv[]`; clock code uses `top_cg_ref_cnt[]` and `afe_ctrl_lock`; DAI and interrupt code use the IRQ and MTKAIF structures to coordinate stream setup and capture timing.

## Dependencies

The header includes ASoC core declarations, Linux list/regmap support, and the common MediaTek `mtk-base-afe.h`. It forward-declares `struct clk` and depends on compile-time configuration for optional debugfs fields.

## Integration Points

This is the central include for MT8195 AFE implementation files. `mt8195-afe-clk.c` consumes `struct mt8195_afe_private` and top-CG IDs; PCM and DAI files consume DAI/memif/IRQ IDs and registration prototypes; machine drivers indirectly rely on the platform-private state being installed in `mtk_base_afe`.

## Risks

The enum values are used as array indexes, so reordering or inserting IDs can break `dai_priv`, memif tables, IRQ tables, and clock-gate reference counts unless all users are updated together. Private-state locking and reference counters require consistent ownership across source files. Optional debugfs fields change the struct layout under configuration, so all direct allocations must use the compiled definition.

## Test/Build Signals

Build signals include successful compilation of all MT8195 AFE units with this shared header and no enum/count mismatches. Runtime signals include successful DAI registration for ADDA, ETDM, and PCM, correct allocation and use of `dai_priv[MT8195_DAI_NUM]`, stable IRQ timing selection through `irq_priv`, and MTKAIF calibration data remaining coherent across ADDA and DMIC paths.
