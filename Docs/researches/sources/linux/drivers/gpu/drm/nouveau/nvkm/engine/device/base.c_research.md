# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/device/base.c

## Purpose
This is the central NVKM device composition file. It maps NVIDIA chipsets to subdevice/engine constructors, identifies hardware from boot registers, builds the device's subdev list, and manages device lifecycle.

## Important APIs/Data Structures
- `nv_devices` and `nv_devices_mutex` track constructed NVKM devices by handle.
- Many `static const struct nvkm_device_chip` tables define per-chip constructor masks for subdevices and engines, including CE, DISP, FIFO, GR, MMU, GSP, PCI, timer, and newer Blackwell/Hopper-era blocks.
- `nvkm_device_find()`, `nvkm_device_subdev()`, and `nvkm_device_engine()` provide lookup helpers.
- `nvkm_device_ctor()`, `nvkm_device_init()`, `nvkm_device_fini()`, and `nvkm_device_del()` implement construction, activation, quiesce, and destruction.

## Control Flow
Construction inserts the device into the global list, maps BAR0 PRI, normalizes GPU endianness, reads boot registers, optionally applies an `NvChipset` override, derives chipset/card type, selects a chip table, rejects unsupported vGPU configurations, determines crystal frequency from straps, initializes interrupts, and instantiates subdevices through layout macros from `<core/layout.h>`. Init runs preinit, performs a poweroff-style fini to reset state, rearms interrupts, initializes subdevs in list order, registers ACPI, and enables thermal clock gating. Fini unregisters ACPI, finalizes subdevs in reverse order, runs platform fini, and unarms interrupts; suspend failures trigger restart of already-finalized subdevs.

## Dependencies
The file depends on `priv.h`, `acpi.h`, device options, BIOS, thermal helpers, interrupt infrastructure, and every constructor referenced by the chip tables through included engine/subdev headers.

## Integration Points
PCI and Tegra wrappers call `nvkm_device_ctor()` with transport-specific `nvkm_device_func` callbacks. User objects call `nvkm_device_init()`/`fini()` through refcounted open/close. Chip table entries connect this core to all generation-specific engine files, including the CE and DISP files in this work item.

## Risks
This file has very high blast radius: a wrong chipset mapping, constructor mask, BAR mapping, endianness assumption, or lifecycle ordering change can break whole-device bring-up. The optional unsupported-chipset path and chipset override are useful for development but can create invalid hardware/function-table combinations.

## Test/Build Signals
Build catches missing constructor symbols and layout macro issues. Runtime signals include correct `NVIDIA <chip>` detection logs, successful PRI mapping, subdevice constructor logs, clean init/fini timing traces, suspend/resume without failed restart messages, and expected class exposure from instantiated engines.
