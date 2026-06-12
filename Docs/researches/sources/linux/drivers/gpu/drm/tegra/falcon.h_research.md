# Research: sources/linux/drivers/gpu/drm/tegra/falcon.h

## Purpose
`falcon.h` defines the public register, firmware-layout, and object contracts for the Tegra Falcon helper. It lets individual DRM engine drivers reuse a common microcontroller boot path without duplicating low-level register offsets.

## Important APIs/data structures
The key structure is `struct falcon`, which contains client-provided `struct device *dev`, MMIO `regs`, and `struct falcon_firmware firmware`. `struct falcon_firmware` stores the requested firmware blob, DMA/physical/virtual addresses, total size, and parsed `bin_data`, `data`, and `code` sections. Firmware headers are represented by `struct falcon_fw_bin_header_v1`, `struct falcon_fw_os_header_v1`, and `struct falcon_firmware_section`.

The exported functions are `falcon_init()`, `falcon_exit()`, `falcon_read_firmware()`, `falcon_load_firmware()`, `falcon_boot()`, `falcon_execute_method()`, and `falcon_wait_idle()`.

## Control flow
This header does not execute logic directly, but it defines the sequence expected by clients: initialize the object, read firmware, map or allocate firmware memory, load/parse the image, boot the microcontroller, and optionally send methods through `falcon_execute_method()`.

## Dependencies
The header only includes Linux integer types directly, but its structures reference kernel types such as `struct firmware`, `dma_addr_t`, `phys_addr_t`, `struct device`, and `void __iomem` that are provided by including translation units. It depends on the register semantics implemented by Falcon-capable Tegra engines.

## Integration points
`nvdec.c` and `nvjpg.c` embed `struct falcon` in their device-private structures and use the register definitions for boot. The firmware section metadata is filled by `falcon.c` and consumed by the same boot path rather than by external callers.

## Risks
The header exposes raw register constants and parsed firmware fields without stronger type safety. Callers must populate `dev`, `regs`, `firmware.virt`, and `firmware.iova` correctly before boot. Because the firmware storage ownership is split between this helper and engine drivers, cleanup paths must match the allocation path.

## Test/build signals
Successful compilation of Falcon users validates prototypes and register names. Runtime validation is indirect through engine boot logs and successful firmware startup on NVDEC/NVJPG devices.
