# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/device/priv.h

## Purpose
This private device header centralizes includes for all NVKM subdevice and engine constructor declarations and declares the core device lifecycle APIs.

## Important APIs/Data Structures
- It includes subdevice headers for ACR, BAR, BIOS, bus, clock, devinit, fault, FB, FSP, fuse, GPIO, GSP, I2C, instmem, LTC, MC, MMU, MXM, PCI, PMU, privring, therm, timer, top, VFN, and volt.
- It includes engine headers for BSP, CE, cipher, display, DMA, FIFO, GR, video engines, SEC/SEC2, SW, VIC, and VP.
- It declares `nvkm_device_ctor()`, `nvkm_device_init()`, and `nvkm_device_fini()`.

## Control Flow
The header has no runtime control flow. It provides compile-time visibility so `base.c`, PCI/Tegra wrappers, and related files can compose devices from many engine/subdevice constructors.

## Dependencies
The header depends on `<core/device.h>` and the many listed engine/subdev headers.

## Integration Points
All device implementation files include this header when they need access to the central constructor or to chip-table constructor symbols. It is the private boundary between transport-specific device wrappers and the core device composition logic.

## Risks
The broad include list increases rebuild scope and can hide dependency creep. Adding or removing engine/subdev headers affects which constructor symbols are visible to `base.c`. Signature changes to lifecycle APIs require coordinated updates in PCI, Tegra, and user object paths.

## Test/Build Signals
Compilation is the key signal. Missing includes generally show up as unknown constructor symbols or incomplete types in `base.c` and transport wrappers.
