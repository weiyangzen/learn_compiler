# Research: sources/linux/sound/soc/amd/vangogh/acp5x.h

## Purpose

`acp5x.h` is the shared Vangogh ACP5x header for PCI, PCM DMA, I2S DAI, and machine driver code. It defines ACP5x register ranges, stream instances, buffer limits, PTE/FIFO/window layout, DAI mode constants, structures, MMIO helpers, byte-count helper, and I2S master-clock programming helper.

## Important APIs/Data Structures

- Constants cover ACP physical base, PCI device ID, power/reset states, interrupt masks, resource ranges, SP/HS I2S register ranges, threshold bits, SRAM PTE offsets, memory-window starts, FIFO offsets, PCM period bounds, slot widths, and TDM/master-mode values.
- `struct i2s_dev_data` stores ACP base, TDM/master state, IRQ, and active SP/HS stream pointers.
- `struct i2s_stream_instance` stores DMA/page data, selected instance, resolution, byte baseline, ACP base, and clock dividers.
- `struct acp5x_platform_info` carries playback/capture instance selection from the machine driver.
- `union acp_i2stdm_mstrclkgen` describes master clock generator bitfields.
- `acp_readl()`, `acp_writel()`, `acp_get_byte_count()`, and `acp5x_set_i2s_clk()` are shared inline helpers.

## Control Flow

The header has no standalone execution. Included drivers use its helpers to normalize absolute register offsets, read the correct SP/HS linear counters, and write master-clock generator fields during I2S trigger start.

## Dependencies

It includes the Vangogh register offset header and `<sound/pcm.h>`, and declares `snd_amd_acp_find_config()` for the PCI driver. The listed Vangogh source files depend on its structures and constants.

## Integration Points

It is the contract among `pci-acp5x.c`, `acp5x-pcm-dma.c`, `acp5x-i2s.c`, and `acp5x-mach.c`. Machine startup fills `acp5x_platform_info`, the DMA component stores `i2s_stream_instance`, and the DAI driver programs format and clocks using the same fields.

## Risks

The MMIO helper convention subtracts `ACP5x_PHY_BASE_ADDRESS`; all callers must use absolute register constants. Master clock bitfield programming depends on divider values computed elsewhere. Fixed SP/HS memory windows and FIFO offsets must match hardware expectations for all Vangogh variants.

## Test/Build Signals

Build signals include successful inclusion by all Vangogh files and resolution of ACP5x constants. Runtime signals include correct SP/HS pointer counters, working master-mode clock generation, valid DMA window programming, and the PCI driver's config-policy call resolving.
