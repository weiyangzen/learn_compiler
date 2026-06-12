# Research: sources/linux/drivers/gpu/drm/tegra/nvjpg.c

## Purpose
`nvjpg.c` implements the Tegra NVJPG JPEG engine host1x client. It manages platform probing, Falcon firmware loading/boot, runtime PM, IOMMU attachment, DRM client registration, and basic memory-context capability reporting.

## Important APIs/data structures
Private state is `struct nvjpg`, containing a `struct falcon`, MMIO regs, Tegra DRM client, device, clock, and SoC config. `struct nvjpg_config` records firmware name and client version. Important routines are host1x init/exit, `nvjpg_load_falcon_firmware()`, runtime resume/suspend, `nvjpg_can_use_memory_ctx()`, probe/remove, and platform driver registration.

## Control flow
Probe coerces the DMA mask, allocates state, gets match data, maps registers, acquires and maxes the clock, initializes Falcon state, fills client fields, registers with host1x, and enables autosuspend runtime PM. Host1x init attaches to IOMMU when available, registers with Tegra DRM, and inherits DMA parameters. Runtime resume enables the clock, loads Falcon firmware if not already loaded, then boots the Falcon. Exit unregisters, suspends, detaches IOMMU, and frees firmware memory according to whether the client used a host1x group/shared domain.

## Dependencies
The file depends on host1x, Tegra DRM client registration, Falcon helpers, clocks, DMA mapping, runtime PM, IOMMU attach, platform resources, and firmware loading.

## Integration points
NVJPG is registered as `HOST1X_CLASS_NVJPG`. Unlike NVDEC, this file does not expose channel open/close or submit ops in its local ops table; it reports memory contexts unsupported and no stream-ID offset. Firmware allocation mirrors the Falcon path in NVDEC.

## Risks
Cleanup assumes firmware memory fields are valid once the client exits; probe or init failures before allocation rely on `falcon_exit()` rather than buffer frees. Memory-context support is explicitly false, so future hardware support would need ops changes. Firmware load and DMA mapping errors must clean up the allocated buffer without leaking shared-domain allocations.

## Test/build signals
Signals include successful firmware request for `nvidia/tegra210/nvjpg.bin`, clock enable, Falcon boot success, host1x client registration, IOMMU attach behavior, and clean runtime suspend/resume cycles.
