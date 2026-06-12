# Research: sources/linux/sound/soc/amd/acp/acp70.c

## Purpose
This file is the ACP7.0/7.1/7.2 generation platform driver. It exposes high-channel-count I2S DAIs, a DMIC DAI, programs a master-clock divider, registers the common PCM component, and restores streams after resume.

## Important APIs/Data Structures
`acp70_dai[]` defines SP, BT, HS I2S DAIs with up to 32 channels and 192 kHz, plus a PDM DMIC capture DAI. Driver callbacks are `acp_acp70_audio_probe()`, `acp_acp70_audio_remove()`, and `acp70_pcm_resume()`. `CLK7_CLK0_DFS_CNTL_N1` and `CLK0_DIVIDER` select the 196.608 MHz audio clock.

## Control Flow
Probe accepts revisions `ACP70_PCI_ID`, `ACP71_PCI_ID`, and `ACP72_PCI_ID`, assigns DAI metadata, writes the DFS divider through `amd_smn_write()`, enables interrupts, registers the PCM component, and enables runtime PM. Resume walks active streams and restores PTE, DMA, I2S, or PDM state.

## Dependencies
It depends on platform-driver support, runtime PM, AMD SMN helpers, `amd.h`, and `acp-mach.h`. It imports `SND_SOC_ACP_COMMON`.

## Integration Points
The PCI parent creates `acp_asoc_acp70` children for ACP70/71/72. Machine common code selects `acp_asoc_acp70.0` for DMIC legacy links, and SoundWire ACPI tables use these revisions for ACP70 pin mapping.

## Risks
The master-clock divider write is unconditional and can fail probe on systems where the SMN path is unavailable. ACP70 DMA page-table offsets differ from older revisions, so this driver must stay aligned with `acp-platform.c` revision handling.

## Test/Build Signals
Build requires SMN and common ACP symbols. Runtime signals include binding on revisions `0x70` through `0x72`, high-rate/high-channel PCM constraints being exposed, successful DFS divider write, and resume without lost stream state.
