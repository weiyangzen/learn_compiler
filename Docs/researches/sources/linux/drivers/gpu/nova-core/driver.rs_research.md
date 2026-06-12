# Research: sources/linux/drivers/gpu/nova-core/driver.rs

## Purpose
This file implements the PCI driver entry point for Nova Core. It matches NVIDIA display-class PCI devices, enables memory access and DMA, maps BAR0, constructs the GPU runtime, and registers an auxiliary `nova-drm` device.

## Important APIs and Data Structures
`NovaCore` is the pinned per-device driver state containing a pinned `Gpu` and an auxiliary registration devres. `Bar0` aliases a 16 MiB PCI BAR mapping. `PCI_TABLE` matches NVIDIA VGA and 3D display-class devices. Constants include `BAR0_SIZE` and `GPU_DMA_BITS` set to 47. `AUXILIARY_ID_COUNTER` allocates monotonically increasing auxiliary device IDs.

## Control Flow
`probe()` enables PCI memory decoding, sets bus mastering, installs a 47-bit DMA mask, maps BAR0, initializes `Gpu::new()`, and registers an auxiliary device named `nova-drm`. `unbind()` delegates teardown work to `Gpu::unbind()`.

## Dependencies
The implementation depends on kernel Rust PCI, DMA, auxiliary bus, devres, pin-init, atomics, and `Gpu` initialization. It also relies on Kconfig selecting auxiliary bus and firmware loader abstractions.

## Integration Points
This is the first Nova Core code reached during device binding. It hands BAR0 and a bound PCI device to lower layers, while the auxiliary registration exposes a companion device for DRM-side functionality.

## Risks
The PCI table matches broad NVIDIA display-class devices, so unsupported chipsets are filtered later in `Gpu::new()`. The auxiliary ID counter does not recycle IDs. The fixed 47-bit DMA mask is documented as Ampere-oriented and may need abstraction for future GPUs or unusual platforms.

## Test/Build Signals
Signals include successful Rust PCI driver compilation, probe logs, correct BAR0 mapping, DMA mask setup success, auxiliary device creation, and clean unbind without sysmem flush warnings from lower layers.
