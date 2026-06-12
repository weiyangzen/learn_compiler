# Research: sources/linux/sound/soc/amd/acp/acp-pdm.c

## Purpose
This file implements the ACP PDM/DMIC CPU DAI operations for capture streams. It programs PDM clocks, channel count, DMA ring-buffer registers, trigger state, and PDM interrupt enablement.

## Important APIs/Data Structures
The exported object is `const struct snd_soc_dai_ops acp_dmic_dai_ops` in namespace `SND_SOC_ACP_COMMON`. Internal callbacks include `acp_dmic_prepare()`, `acp_dmic_dai_trigger()`, `acp_dmic_hwparams()`, `acp_dmic_dai_startup()`, and `acp_dmic_dai_shutdown()`. The callbacks operate on `struct acp_chip_info` and per-stream `struct acp_stream`.

## Control Flow
Startup tags the stream as `DMIC_INSTANCE`, sets the PDM IRQ bit and PTE/register offsets, and enables PDM DMA interrupts. hw_params accepts 2, 4, or 6 channels, rejects non-`S32_LE` formats, writes the channel mask, and sets decimation to 64. prepare programs clock/misc control and ring-buffer address/size/watermark, choosing ACP7x DMIC memory window for ACP70+ revisions. trigger starts or stops PDM DMA and polls until the enable bit reaches the requested state. shutdown clears the PDM interrupt mask.

## Dependencies
It depends on ASoC DAI APIs, PCM params, MMIO helpers, timeout polling, and register definitions from `amd.h`/`chip_offset_byte.h`.

## Integration Points
Generation platform drivers include `acp-pdm-dmic` DAIs whose `.ops` point at `acp_dmic_dai_ops`. `acp-platform.c` sets up buffer PTEs and DMA page tables before prepare. Machine drivers attach `dmic-codec` links to this CPU DAI.

## Risks
The accepted channel counts and `S32_LE` format are strict. Trigger polling failures expose hardware or clock issues. ACP70+ uses a different physical window, so revision comparisons must remain aligned with register definitions. Interrupt masks must be disabled on shutdown to avoid stale IRQs.

## Test/Build Signals
Build requires `ACP_WOV_*` register macros and `readl_poll_timeout_atomic()`. Runtime validation includes DMIC capture opening, correct 2/4/6-channel negotiation, successful trigger polling, and period interrupts without timeout or invalid-format errors.
