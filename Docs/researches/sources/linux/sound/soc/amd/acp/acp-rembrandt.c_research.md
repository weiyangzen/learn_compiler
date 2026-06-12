# Research: sources/linux/sound/soc/amd/acp/acp-rembrandt.c

## Purpose
This is the ACP Rembrandt generation platform driver. It defines Rembrandt DAI capabilities, performs optional SoC master-clock generation, registers the common ACP PCM component, and restores active streams after system resume.

## Important APIs/Data Structures
`acp_rmb_dai[]` defines SP, BT, HS I2S DAIs and a PDM DMIC DAI. `acp6x_master_clock_generate()` writes MP1 SMN message registers to request the 196.608 MHz audio clock. Driver callbacks are `rembrandt_audio_probe()`, `rembrandt_audio_remove()`, and `rmb_pcm_resume()`.

## Control Flow
Probe validates `ACP_RMB_PCI_ID`, stores the platform device as `chip->dev`, assigns the DAI table, optionally generates MCLK when I2S is configured and `soc_mclk` is set, enables ACP interrupts, registers the PCM component, and enables runtime PM. Resume regenerates MCLK when needed, walks `chip->stream_list`, restores PTE/DMA programming, and calls I2S or PDM restore helpers based on `stream->dai_id`.

## Dependencies
It depends on platform-driver APIs, runtime PM, AMD SMN helpers, `amd.h`, `acp-mach.h`, and `../mach-config.h`. DAI ops come from `asoc_acp_cpu_dai_ops` and `acp_dmic_dai_ops`.

## Integration Points
The PCI parent creates a platform device named `acp_asoc_rembrandt`. `acp-mach-common.c` uses `acp_asoc_rembrandt.0` as the platform component for legacy Rembrandt links. Common PCM registration and resume helpers come from `acp-platform.c` and I2S/PDM common code.

## Risks
SMN clock programming can fail and abort probe/resume setup. The file comment still says Renoir, so maintainers must rely on driver names and revision checks. Resume assumes stream private data and runtime remain valid while holding the chip spinlock.

## Test/Build Signals
Build requires AMD node/SMN helpers and ACP common namespace imports. Runtime signals include binding only on revision `0x6f`, successful MCLK request on relevant boards, visible SP/BT/HS/DMIC DAIs, and no stream restoration errors after suspend.
