# Research: sources/linux/sound/soc/amd/acp/acp-renoir.c

## Purpose
This is the ACP Renoir generation platform driver. It exposes Renoir SP/BT I2S and PDM DMIC DAIs, registers the common PCM component, enables interrupts, and restores active streams after system resume.

## Important APIs/Data Structures
`acp_renoir_dai[]` defines `acp-i2s-sp`, `acp-i2s-bt`, and `acp-pdm-dmic`. Driver callbacks are `renoir_audio_probe()`, `renoir_audio_remove()`, and `rn_pcm_resume()`. The DAI entries use `asoc_acp_cpu_dai_ops` for I2S and `acp_dmic_dai_ops` for DMIC.

## Control Flow
Probe retrieves platform data from the PCI-created child, rejects non-Renoir revisions, stores the device pointer, assigns DAI metadata, enables interrupts, registers the common ACP platform component, and configures runtime PM autosuspend. Remove disables interrupts and unregisters the platform component. Resume iterates active streams, restores PTE/DMA page tables, and calls the relevant I2S or PDM restoration helper.

## Dependencies
It depends on `amd.h`, `acp-mach.h`, platform-driver support, ASoC DAI definitions, DMA mapping, and runtime PM. It imports `SND_SOC_ACP_COMMON`.

## Integration Points
The PCI parent selects this driver for `ACP_RN_PCI_ID` and creates an `acp_asoc_renoir` child. Machine-card common code refers to `acp_asoc_renoir.0` when building legacy platform components.

## Risks
Renoir has fewer DAIs and narrower capture capabilities than newer ACP revisions, so copying newer link assumptions into Renoir can expose nonexistent HS or high-channel streams. `acp_platform_register()` return is not checked here, which can make component registration problems harder to diagnose.

## Test/Build Signals
Build requires common ACP exports. Runtime signals include successful binding on revision `0x01`, visible SP/BT/PDM DAI registration, working 48 kHz capture constraints, and stream restoration across suspend without invalid DAI IDs.
