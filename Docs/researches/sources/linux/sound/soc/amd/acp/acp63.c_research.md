# Research: sources/linux/sound/soc/amd/acp/acp63.c

## Purpose
This file is the ACP6.3 generation platform driver. It defines ACP63 I2S/PDM DAIs, programs the I2S master clock when required, registers the common PCM component, and restores active streams during resume.

## Important APIs/Data Structures
`acp63_dai[]` defines SP, BT, HS I2S DAIs and `acp-pdm-dmic`. `union clk_pll_req_no` models the PLL request register fields used by `acp63_i2s_master_clock_generate()`. Driver callbacks are `acp63_audio_probe()`, `acp63_audio_remove()`, and `acp63_pcm_resume()`.

## Control Flow
Probe validates `ACP63_PCI_ID`, assigns DAI metadata to `chip`, optionally programs PLL/DFS MCLK when I2S and `soc_mclk` are enabled, enables ACP interrupts, registers the common PCM component, and enables runtime PM. Resume repeats MCLK generation when needed, iterates live streams, restores PTE/DMA, then restores I2S or PDM parameters.

## Dependencies
It depends on platform-driver APIs, runtime PM, AMD SMN register access, `amd.h`, `acp-mach.h`, and `../mach-config.h`. It imports `SND_SOC_ACP_COMMON`.

## Integration Points
The PCI parent creates `acp_asoc_acp63` children for revision `0x63`. Legacy machine common code uses `acp_asoc_acp63.0` for ACP63 DAI links, while SoundWire tables use ACP63 revision IDs for pin mapping and machine selection.

## Risks
PLL and DFS SMN writes are hardware-sensitive and can fail probe. The clock path includes a conditional write that appears to re-write `PLL_FRANCE_EN` when already set; changes should be validated against hardware documentation. Like other generation files, unhandled `acp_platform_register()` failure can be missed by probe.

## Test/Build Signals
Build requires AMD SMN helpers and common ACP exports. Runtime signals include successful binding only on revision `0x63`, visible SP/BT/HS/DMIC DAIs, successful MCLK setup on boards needing SoC MCLK, and clean stream restoration after suspend.
