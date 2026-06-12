# Research: sources/linux/sound/soc/amd/acp-pcm-dma.c

## Purpose
This file implements the legacy AMD ACP PCM platform driver and DMA engine programming for ACP 2.x style playback and capture paths. It manages ACP power/reset, SRAM banks, page tables, DMA descriptors, interrupts, PCM callbacks, and runtime power management.

## Important APIs and Data Structures
- `acp_pcm_hardware_*` and `acp_st_pcm_hardware_*` describe generic and Stoney playback/capture constraints.
- `struct audio_substream_data` from `acp.h` is the per-substream DMA runtime, including DMA address, pages, I2S instance, descriptor indices, SRAM bank, byte-count registers, and MMIO base.
- `struct audio_drv_data` tracks active ACP streams, MMIO base, ASIC type, and delay.
- DMA helpers include `config_acp_dma_channel()`, `config_dma_descriptor_in_sram()`, `set_acp_sysmem_dma_descriptors()`, `set_acp_to_i2s_dma_descriptors()`, `acp_pte_config()`, `config_acp_dma()`, `acp_dma_start()`, and `acp_dma_stop()`.
- PCM component callbacks are collected in `acp_asoc_platform`, including open, hw_params, pointer, delay, prepare, trigger, new, and close.

## Control Flow
Platform probe maps ACP MMIO, initializes ACP power/reset, requests the DMA IRQ, allocates driver data, enables runtime PM, and registers an ASoC component. PCM open selects the right hardware constraints and per-stream runtime based on stream direction and ACP/I2S instance. `hw_params()` allocates DMA pages, configures ACP page tables, chooses DMA channels/descriptors, and programs system-memory to SRAM and SRAM to I2S paths for playback or the reverse for capture. Trigger start enables DMA channels and hardware flow; trigger stop stops channels. IRQ handling acknowledges DMA completions and notifies ALSA period elapsed for active streams. PM callbacks deinitialize and restore ACP state across suspend/resume and runtime suspend/resume.

## Dependencies
The driver depends on ACP register definitions from `acp.h` and included ACP register headers, ASoC component PCM APIs, DMA mapping, IRQ handling, platform resources, runtime PM, and legacy machine drivers that provide `struct acp_platform_info`.

## Integration Points
Machine drivers reference this platform as `acp_audio_dma.0`. The component provides PCM services for ACP CPU DAI links and uses platform data to map playback/capture to I2S SP, BT, or MICSP instances. It exports `acp_bt_uart_enable` for other AMD ACP code paths.

## Risks
This driver directly programs many hardware registers with ASIC-specific branches, so descriptor index, SRAM bank, or PTE offset mistakes can corrupt audio DMA. Stream state is split between component driver data and substream runtime data. Runtime PM and system suspend restore paths must preserve enough state to restart active streams. IRQ handling must correctly map completion status to active substreams, or period notifications can be lost.

## Test and Build Signals
Build requires `CONFIG_SND_SOC_AMD_ACP` and ACP register headers. Runtime signals include successful ACP reset/power-on, IRQ registration, PCM open with correct constraints for ASIC type, stable period interrupts, correct pointer/delay reporting, and stream recovery after runtime and system suspend/resume.
