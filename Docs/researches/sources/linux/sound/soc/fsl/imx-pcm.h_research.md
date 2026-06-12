# Research: sources/linux/sound/soc/fsl/imx-pcm.h

## Purpose
`imx-pcm.h` declares common PCM initialization interfaces and shared constants for i.MX SSI PCM backends. It abstracts whether a platform uses DMAengine PCM or the older FIQ PCM implementation.

## Important APIs/Data Structures
- `IMX_SSI_DMABUF_SIZE` and `IMX_DEFAULT_DMABUF_SIZE` define 64 KiB default/fixed buffer sizes.
- `struct imx_pcm_fiq_params` carries IRQ, MMIO base, and TX/RX DMA parameter pointers for FIQ setup.
- `imx_pcm_dma_init()` is available when `CONFIG_SND_SOC_IMX_PCM_DMA` is enabled; otherwise an inline stub returns `-ENODEV`.
- `imx_pcm_fiq_init()` and `imx_pcm_fiq_exit()` are available when `CONFIG_SND_SOC_IMX_PCM_FIQ` is enabled; otherwise stubs return/do nothing.

## Control Flow
The header itself has no runtime flow. Callers choose DMA or FIQ initialization based on platform capabilities and Kconfig. Disabled backends fail early through inline stubs.

## Dependencies
- Includes `linux/dma/imx-dma.h`.
- FIQ params reference `struct snd_dmaengine_dai_dma_data`, so including users must be in the ASoC/DMAengine context.

## Integration Points
- Used by i.MX SSI code and by `imx-pcm-dma.c` and `imx-pcm-fiq.c`.
- Provides one compile-time stable interface for alternative PCM transport backends.

## Risks
- The FIQ buffer size comment warns that the FIQ handler depends on the exact size; changing it can break assembly/runtime assumptions.
- Disabled backend stubs return `-ENODEV`, so callers need fallback logic if both backends are optional.

## Test/Build Signals
- Build signal is correct conditional compilation for DMA-only, FIQ-only, both, or neither.
- Runtime signal is successful PCM backend registration through one of the declared initializers.
