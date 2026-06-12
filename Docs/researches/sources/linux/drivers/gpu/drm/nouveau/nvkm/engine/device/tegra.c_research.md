# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/device/tegra.c

## Purpose
This file implements NVKM device creation for Tegra platform GPUs, including regulator/clock/reset sequencing, optional IOMMU setup, platform resources, and fallback behavior when the platform driver is disabled.

## Important APIs/Data Structures
- `nvkm_device_tegra_power_up()` and `_power_down()` sequence regulator, GPU/ref/pwr clocks, reset, and powergate clamp handling.
- `nvkm_device_tegra_probe_iommu()` creates and attaches an IOMMU domain, chooses a page shift, and initializes an NVKM MM allocator for GPU-addressable IOVA space.
- `nvkm_device_tegra_func` supplies transport callbacks for Tegra resources, IRQ, destructor, and non-coherent CPU behavior.
- `nvkm_device_tegra_new()` is the platform constructor.

## Control Flow
When enabled, construction allocates the Tegra wrapper, maps platform MMIO resource 0, acquires optional regulator and required reset/clocks, sets or reads GPU clock rate, sets the DMA mask from `iommu_bit`, probes IOMMU, powers up the GPU, records Tegra speedo data, and calls `nvkm_device_ctor()`. Errors unwind through powerdown, IOMMU removal, and free paths. If `CONFIG_NOUVEAU_PLATFORM_DRIVER` is disabled, the constructor returns `-ENOSYS`.

## Dependencies
The file depends on `<core/tegra.h>`, `priv.h`, Linux platform, clock, reset, regulator, IOMMU, and Tegra powergate/SKU APIs. Some IOMMU cleanup is conditional on ARM DMA/IOMMU configuration.

## Integration Points
Platform probe code calls `nvkm_device_tegra_new()`. The shared device core uses the transport callbacks to discover BAR-like resources and the named `"stall"` IRQ. The destructor powers down hardware and releases IOMMU resources.

## Risks
Power sequencing is timing-sensitive and has multiple conditional hardware paths. IOMMU page-size compatibility can disable IOMMU use. Resource acquisition failures must unwind exactly once. Non-coherent CPU behavior affects memory management assumptions.

## Test/Build Signals
Build must pass with platform driver enabled and disabled. Runtime validation includes successful probe, correct clock/reset/regulator sequencing, stall IRQ discovery, IOMMU attach or graceful fallback, and clean removal/powerdown.
