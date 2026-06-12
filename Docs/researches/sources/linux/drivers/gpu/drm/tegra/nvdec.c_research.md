# Research: sources/linux/drivers/gpu/drm/tegra/nvdec.c

## Purpose
`nvdec.c` implements the Tegra NVDEC video decoder host1x client. It supports Falcon-based firmware boot on older SoCs and RISC-V bootrom firmware loading on Tegra234, manages clocks/reset/runtime PM, registers the DRM client, and exposes a submission channel.

## Important APIs/data structures
Private state is `struct nvdec`, containing `struct falcon`, MMIO regs, DRM client, host1x channel, device, bulk clocks, reset, SoC config, RISC-V helper state, and carveout base. `struct nvdec_config` describes firmware name, version, SID support, RISC-V support, and extra clocks. Client ops include channel open/close, submit, stream ID offset, and memory-context support.

## Control flow
Probe coerces DMA mask, allocates state, maps registers, gets clocks, sets clock rate, reads host1x class, and either initializes RISC-V descriptors/carveout/reset or Falcon state. Host1x init attaches IOMMU, requests a channel and syncpoint, registers the DRM client, and inherits DMA parameters. Runtime resume enables clocks, then boots either RISC-V bootloader plus OS firmware through the carveout and bootrom registers or loads/boots Falcon firmware. Runtime suspend stops the channel and disables clocks. Exit unregisters and frees firmware buffers.

## Dependencies
The file depends on host1x, Tegra DRM submit, Falcon and RISC-V helpers, Tegra memory controller carveouts, clocks, resets, DMA mapping, runtime PM, IOMMU, and `vic.h` stream-ID/transaction configuration macros.

## Integration points
NVDEC jobs enter through `tegra_drm_submit` on a host1x channel. Firmware memory may come from coherent DMA or the shared Tegra DRM allocation domain. Stream ID programming integrates with memory contexts on SID-capable SoCs.

## Risks
There are two distinct firmware paths with different cleanup and reset requirements. Shared-domain firmware allocations need a separate `dma_map_single()` for cache maintenance. RISC-V boot relies on device-tree descriptor offsets and memory controller carveout index 1. Cleanup assumes firmware storage was allocated if the client initialized.

## Test/build signals
Signals include firmware file availability for Tegra210/186/194, valid RISC-V descriptor properties on Tegra234, successful channel/syncpoint/IOMMU setup, no Falcon timeout, no RISC-V bootrom retcode error, and valid NVDEC submissions.
