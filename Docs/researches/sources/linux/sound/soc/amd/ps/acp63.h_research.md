# Research: sources/linux/sound/soc/amd/ps/acp63.h

## Purpose

This header is the common AMD ACP6.3, ACP7.0, and ACP7.1/7.2 platform header for Pink Sardine-era ASoC support. It defines device IDs, MMIO ranges, reset/power/interrupt constants, PDM and SoundWire DMA limits, buffer constraints, SoundWire stream-to-IRQ mapping helpers, shared platform data structures, hardware operation callbacks, and inline wrappers for platform-specific ACP operations.

## Important APIs/Data Structures

Key constants include `ACP_DEVICE_ID`, `ACP63_REG_START`, `ACP63_REG_END`, PCI revision IDs `ACP63_PCI_REV`, `ACP70_PCI_REV`, `ACP71_PCI_REV`, and `ACP72_PCI_REV`, reset and PGFSM power-state masks, timeout values, PDM capture constraints, SoundWire manager addresses, DMA interrupt masks, stream limits, memory window and PTE offsets, FIFO offsets, and buffer size limits.

Important enums include `enum acp_config`, `enum amd_acp63_sdw0_channel`, `enum amd_acp63_sdw1_channel`, and `enum amd_acp70_sdw_channel`. Important structs include `pdm_stream_instance`, `pdm_dev_data`, `sdw_dma_dev_data`, `acp_sdw_dma_stream`, `union acp_sdw_dma_count`, `sdw_dma_ring_buf_reg`, `acp_hw_ops`, and `acp63_dev_data`.

Public functions and wrappers include `acp63_hw_init_ops()`, `acp70_hw_init_ops()`, `snd_amd_acp_find_config()`, and inline dispatchers `acp_hw_init()`, `acp_hw_deinit()`, `acp_hw_get_config()`, `acp_hw_sdw_dma_irq_thread()`, `acp_hw_suspend()`, `acp_hw_resume()`, `acp_hw_suspend_runtime()`, and `acp_hw_runtime_resume()`.

## Control Flow

Most runtime control flow is delegated through `struct acp_hw_ops`. The inline wrappers check that the device data, ops table, and requested callback are present, then call the platform-specific implementation through `ACP_HW_OPS`; otherwise they return `-EOPNOTSUPP` for integer-returning operations or do nothing for void operations. Suspend and resume wrappers retrieve `struct acp63_dev_data` with `dev_get_drvdata(dev)` before dispatching.

SoundWire IRQ bit selection is encoded through macros such as `ACP63_SDW0_DMA_TX_IRQ_MASK(i)`, `ACP63_SDW0_DMA_RX_IRQ_MASK(i)`, `ACP63_SDW1_DMA_IRQ_MASK(i)`, `ACP70_SDW0_DMA_TX_IRQ_MASK(i)`, `ACP70_SDW0_DMA_RX_IRQ_MASK(i)`, `ACP70_SDW1_DMA_TX_IRQ_MASK(i)`, and `ACP70_SDW1_DMA_RX_IRQ_MASK(i)`. These macros calculate interrupt bit positions from stream IDs.

## Dependencies

The header includes `<linux/soundwire/sdw_amd.h>` and `<sound/acp63_chip_offset_byte.h>`. It depends on kernel and ALSA/SoundWire types such as `struct device`, `struct pci_dev`, `struct platform_device`, `struct mutex`, `struct snd_pcm_substream`, `struct resource`, `dma_addr_t`, `void __iomem`, `struct sdw_amd_acpi_info`, and `struct sdw_amd_ctx`. It also uses kernel macros and error codes including `BIT()`, `GENMASK()`, and `-EOPNOTSUPP`.

## Integration Points

This header ties together the ACP PCI driver, PDM DMA controller, SoundWire DMA controller, machine driver, DMIC codec platform device, and SoundWire manager discovery. `struct acp63_dev_data` is the central context shared across those pieces, carrying MMIO base, resources, ops, platform devices, ACPI SoundWire info, selected machine table, config flags, revision IDs, subsystem IDs, pad state, wake-event flags, and per-stream DMA interrupt status arrays.

The `acp_hw_ops` callbacks let ACP6.3 and ACP7.0 implementations share common driver code while specializing init, deinit, BIOS config detection, SoundWire DMA IRQ threading, and system/runtime power management. The constants for PDM and SoundWire buffers integrate with ALSA PCM hardware constraints.

## Risks

The stream-to-IRQ macros rely on valid stream ID ranges. Passing a playback ID into an RX macro, or an ACP6.3 stream ID into an ACP7.0-specific path, can compute the wrong bit position. The central context contains many platform flags; inconsistent updates to `is_sdw_dev`, `is_pdm_dev`, `is_pdm_config`, `is_sdw_config`, and `sdw_en_stat` can cause device creation or power management mismatches. The inline wrappers hide missing callback implementations by returning `-EOPNOTSUPP`, so callers must handle that explicitly. Shared register access uses `acp_lock`; callers that bypass it can race on common ACP registers.

## Test/Build Signals

Build signals include successful compilation of all PS objects that include this header and no unresolved references for `acp63_hw_init_ops`, `acp70_hw_init_ops`, or `snd_amd_acp_find_config`. Runtime signals include correct PCI revision dispatch, ACP init/deinit success, stable suspend and runtime suspend/resume, PDM capture with the declared period constraints, SoundWire stream playback/capture with matching IRQ status bits, correct wake-event handling on ACP7.x, and clean module unload without stale platform devices.
