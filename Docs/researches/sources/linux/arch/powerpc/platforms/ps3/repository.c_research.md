# Research: sources/linux/arch/powerpc/platforms/ps3/repository.c

## Purpose
This file is the PS3 platform's repository access layer. It translates Linux-side queries about buses, devices, interrupts, MMIO regions, storage layout, CPUs, memory regions, SPU reservations, virtual UART ports, boot data, and BE processor properties into LV1 repository node reads. It also optionally writes high-memory repository nodes when `CONFIG_PS3_REPOSITORY_WRITE` is enabled.

## Important APIs/data structures
`make_first_field()` and `make_field()` encode repository path components into the 64-bit LV1 naming format. `read_node()` is the core primitive around `lv1_read_repository_node()`, including automatic substitution of the current logical partition ID. Public readers include `ps3_repository_read_bus_*()`, `ps3_repository_read_dev_*()`, `ps3_repository_read_stor_dev_*()`, `ps3_repository_read_highmem_*()`, `ps3_repository_read_spu_resource_id()`, `ps3_repository_read_be_*()`, and `ps3_repository_read_boot_dat_info()`. Discovery helpers operate on `struct ps3_repository_device`, notably `ps3_repository_find_bus()`, `ps3_repository_find_device()`, `ps3_repository_find_device_by_id()`, `ps3_repository_find_interrupt()`, and `ps3_repository_find_reg()`.

## Control flow
Most exported helpers build a four-field repository node name, call `read_node()`, then decode returned `u64` values into enum or scalar outputs. Enumeration follows a simple pattern: find a bus by type, read its device count, then iterate devices and optionally resources until a match is found or the fixed search bound of 10 is exhausted. Composite helpers such as `ps3_repository_read_stor_dev_info()`, `ps3_repository_read_highmem_info()`, and `ps3_repository_read_boot_dat_info()` chain smaller reads and stop on the first error. The optional write path first attempts `lv1_create_repository_node()` and falls back to `lv1_write_repository_node()`.

## Dependencies
The file depends almost entirely on LV1 hypervisor calls from `<asm/lv1call.h>` and PS3 platform definitions from `platform.h`, including enums, `struct ps3_repository_device`, and `ps3_result()` string formatting. Debug-only dump routines rely on `pr_devel()` logging.

## Integration points
Other PS3 platform files consume this layer for machine setup and device bring-up. `time.c` uses BE timebase frequency readers, `spu.c` uses SPU resource enumeration, and bus/device code uses bus/device/interrupt/register lookup helpers. The repository contract is therefore a platform-wide metadata source rather than a driver-local detail.

## Risks
The implementation hard-codes iteration limits of 10 buses/devices/resources, so firmware layouts outside those assumptions would be invisible. Many readers assign outputs after `read_node()` even on error, which is safe only because temporary locals are zero-initialized in most paths. Error translation collapses LV1 failures to `-ENOENT` or `-ENODEV`, which can hide more specific hypervisor failure modes. The write support is narrowly scoped to highmem nodes and assumes repository mutation is safe at runtime.

## Test/build signals
Build behavior is controlled by `CONFIG_PS3_REPOSITORY_WRITE` and `DEBUG`. Success is observable indirectly through PS3 boot-time discovery, SPU enumeration, timebase calibration, storage region parsing, and optional debug dump helpers such as `ps3_repository_dump_bus_info()`. The file has no standalone initcall, so failures surface when dependent PS3 subsystems initialize.
