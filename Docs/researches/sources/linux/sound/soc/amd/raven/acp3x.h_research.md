# Research: sources/linux/sound/soc/amd/raven/acp3x.h

## Purpose

`acp3x.h` is the shared Raven ACP3x header for PCI, PCM DMA, and I2S DAI drivers. It defines ACP3x register ranges, stream instances, buffer limits, FIFO/window layout, TDM constants, driver data structures, and helper MMIO/byte-count routines.

## Important APIs/Data Structures

- Constants describe ACP3x MMIO base/range, I2S and BT TDM subranges, interrupt threshold bits, power/reset states, memory-window starts, FIFO offsets, and PCM buffer limits.
- `struct acp3x_platform_info` carries playback/capture I2S instance selection and capture channel metadata from machine/card code.
- `struct i2s_dev_data` holds ACP base, TDM state, IRQ, selected instance, and active substream pointers.
- `struct i2s_stream_instance` stores stream DMA address, page count, instance, channels, resolution, byte baseline, and ACP base.
- `rv_readl()` and `rv_writel()` adapt absolute register offsets to the mapped ACP BAR.
- `acp_get_byte_count()` reads the instance/direction-specific linear position counters.

## Control Flow

This header has no standalone runtime flow. Included source files use its constants to select registers and its inline helpers for MMIO access and PCM pointer accounting. The byte-count helper dispatches by playback/capture and SP/BT instance.

## Dependencies

It includes `chip_offset_byte.h` for Raven register names and `<sound/pcm.h>` for stream direction constants. The structures are consumed by the listed Raven PCI, PCM DMA, and I2S files.

## Integration Points

The header is the contract between `pci-acp3x.c`, `acp3x-pcm-dma.c`, and `acp3x-i2s.c`. It keeps register naming and stream-private layout consistent across the platform parent, DMA component, and CPU DAI.

## Risks

The MMIO helpers subtract `ACP3x_PHY_BASE_ADDRESS`; callers must pass addresses formed from the mapped BAR plus absolute register constants. The byte-count helper combines high and low values with bitwise OR rather than an explicit shift, so correctness depends on how those hardware counters are represented. Fixed memory windows and PTE offsets must stay aligned with the hardware register documentation.

## Test/Build Signals

Build signals are successful inclusion by all Raven source files and resolution of `mmACP_*` register names. Runtime signals are correct MMIO access, valid pointer readings for SP/BT playback/capture, and no mismatch between platform-created resources and constants defined here.
