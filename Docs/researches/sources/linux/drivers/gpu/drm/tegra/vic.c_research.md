# Research: sources/linux/drivers/gpu/drm/tegra/vic.c

## Purpose
This file implements the Tegra VIC engine platform driver. It registers VIC as a Host1x and Tegra DRM client, loads Falcon firmware, boots the engine, manages runtime power, exposes job-submission callbacks, and handles SoC-specific firmware/version/stream-ID support.

## Important APIs/Data Structures
- `struct vic_config` stores firmware filename, UAPI engine version, and whether the SoC supports stream IDs.
- `struct vic` contains the Falcon core, MMIO registers, Tegra DRM client, Host1x channel, device, clock, reset, context-isolation capability, and config pointer.
- `vic_boot()` programs stream-ID registers and clock-gating, boots Falcon firmware, and handles older firmware requiring FCE microcode setup through Falcon methods.
- `vic_load_firmware()` reads firmware, allocates coherent or Tegra DRM shared-domain memory, loads it into Falcon state, maps shared-domain memory for cache maintenance, and determines whether memory contexts can be used.
- `vic_init()` and `vic_exit()` attach/detach Host1x IOMMU state, allocate/free channels and syncpoints, and register/unregister the Tegra DRM client.
- `vic_runtime_resume()` and `vic_runtime_suspend()` power the engine around firmware boot and channel stop.

## Control Flow
Probe coerces the DMA mask from the Host1x parent, allocates state and one syncpoint pointer, maps registers, obtains and maximizes the clock, optionally gets reset, initializes Falcon, fills the Host1x client and Tegra DRM client structures, registers with Host1x, and enables autosuspended runtime PM.

Host1x initialization attaches to the IOMMU, requests a channel and syncpoint, registers the DRM client, and inherits DMA parameters from the parent Host1x device. Runtime resume enables the clock, deasserts reset, loads firmware if needed, and boots the Falcon. Boot configures stream IDs for data and firmware paths when supported, sets clock-gating, boots Falcon, and programs old-FCE firmware metadata when the firmware header indicates it is needed. Runtime suspend stops the channel, asserts reset, waits, and disables the clock.

On exit, the driver unregisters the DRM client, forces runtime suspend, frees syncpoint/channel/IOMMU state, clears inherited DMA params, and frees firmware memory using the matching allocation path for shared vs non-shared Host1x groups.

## Dependencies
The file depends on Linux platform, OF, clock, reset, runtime PM, DMA/IOMMU, delay, and module APIs; Host1x channel/syncpoint/client APIs; Tegra PMC stream-ID helpers; Falcon firmware helpers; and Tegra DRM allocation/client registration/submission helpers.

## Integration Points
The `tegra_drm_client_ops` expose shared-channel open/close, `tegra_drm_submit`, stream-ID offset lookup, and memory-context support to the UAPI and submit code. The OF match table binds Tegra124, Tegra210, Tegra186, Tegra194, and Tegra234 compatible strings to firmware names and versions. `MODULE_FIRMWARE()` entries declare firmware dependencies per enabled SoC family.

## Risks
Firmware format details drive FCE setup and context-isolation decisions; old firmware disables context isolation because firmware accesses FCE through the data stream ID. Firmware allocation has two paths with different free/unmap requirements, so cleanup must match `client->group`. `vic_load_firmware()` uses a static mutex and caches firmware in `vic->falcon.firmware.virt`; failures during partial load must leave consistent state. Stream-ID setup is conditional on both SoC support and stream-ID lookup success. Runtime resume failures must reassert reset and disable clocks to avoid leaving the engine partially powered.

## Test/Build Signals
Build signals include Falcon helper availability and firmware path macros for configured Tegra SoCs. Runtime signals include successful Host1x client registration, firmware request/load success, Falcon boot and idle wait success, VIC DRM client version reported through channel open, context-isolation capability matching firmware generation, successful autosuspend/resume across submits, and clean unload without leaked firmware DMA mappings.
