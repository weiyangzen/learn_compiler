# Research: sources/linux/sound/soc/atmel/atmel-pcm.h

## Purpose
This header defines the shared contract between the Atmel SSC CPU DAI and the PDC/DMAEngine PCM backends.

## Important APIs and Data Structures
`ATMEL_SSC_DMABUF_SIZE` fixes the legacy SSC DMA buffer size at 64 KiB. `struct atmel_pdc_regs` names PDC pointer/counter/control registers for one direction. `struct atmel_ssc_mask` groups SSC enable/disable/error/end flags and PDC enable/disable bits. `struct atmel_pcm_dma_params` carries a stream name, PDC transfer size, SSC device, register/mask pointers, substream, and PCM interrupt callback. The header declares or stubs `atmel_pcm_pdc_platform_register()` and `atmel_pcm_dma_platform_register()`.

## Control Flow
There is no standalone flow. The SSC DAI initializes `atmel_pcm_dma_params` and assigns them to streams; PCM backends fill `dma_intr_handler`; the SSC interrupt handler calls that handler for matching status bits.

## Dependencies
It depends on `<linux/atmel-ssc.h>` and on Kconfig symbols `CONFIG_SND_ATMEL_SOC_PDC` and `CONFIG_SND_ATMEL_SOC_DMA` for conditional prototypes. It also assumes ALSA types are visible to includers.

## Integration Points
Included by `atmel_ssc_dai.c`, `atmel-pcm-pdc.c`, and `atmel-pcm-dma.c`. It is the shared ABI for both legacy PDC and DMAEngine SSC PCM paths.

## Risks
The `ssc_readx`/`ssc_writex` macros use raw MMIO access and expect correct register offsets. Stub registration functions return success when a backend is disabled, so Kconfig/Makefile consistency is important to avoid silently missing PCM functionality.

## Test and Build Signals
Build signals are successful compilation for PDC-only, DMA-only, both, and disabled helper combinations. Runtime signals are SSC DAI stream setup finding valid DMA params and the chosen PCM backend receiving interrupt callbacks.
