# Research: sources/linux/drivers/gpu/drm/tegra/riscv.c

## Purpose
`riscv.c` provides helper routines for booting Tegra DRM RISC-V firmware through a hardware bootrom interface, currently used by RISC-V-based NVDEC firmware on newer Tegra SoCs.

## Important APIs/data structures
The public functions are `tegra_drm_riscv_read_descriptors()` and `tegra_drm_riscv_boot_bootrom()`. They operate on `struct tegra_drm_riscv`, which contains a device, register base, and bootloader/OS descriptors. Register macros define CPU control, bootrom return code, DMA configuration, manifest/code/data DMA address registers, and security GSCID fields.

## Control flow
`tegra_drm_riscv_read_descriptors()` reads six device-tree properties for bootloader and OS manifest/code/data offsets, then rejects the all-zero descriptor case. `tegra_drm_riscv_boot_bootrom()` selects the RISC-V core, computes shifted DMA addresses from a base image address plus descriptor offsets, programs manifest/code/data pointers, writes GSCID and locked DMA config, starts the CPU, and polls the bootrom return code until it reports pass or times out.

## Dependencies
The file depends on device-tree property reads, MMIO accessors, `readl_poll_timeout()`, device logging, and address helpers such as `lower_32_bits()`/`upper_32_bits()`. It uses declarations from `riscv.h`.

## Integration points
`nvdec.c` initializes `tegra_drm_riscv` with its device and register window, obtains the firmware carveout base from the memory controller, reads descriptors during probe, and calls the boot helper during runtime resume for bootloader and firmware stages.

## Risks
Descriptor offsets come from device tree and are not range-checked against carveout size in this helper. DMA addresses are shifted right by 8 before programming, so alignment expectations must be met by firmware/carveout layout. The bootrom result poll only accepts the PASS code and logs the raw return code on timeout.

## Test/build signals
Signals include all required descriptor properties present, descriptors not all zero, bootrom return code reaching PASS within 100 ms, and no NVDEC "failed to execute bootloader/firmware" logs.
