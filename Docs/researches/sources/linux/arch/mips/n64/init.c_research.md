# Research: sources/linux/arch/mips/n64/init.c

## Purpose
Bootstraps Nintendo 64 platform support. It defines the system type, initializes the command line and memory map, registers simple platform devices for N64 peripherals, and programs a basic framebuffer mode through the RDP.

## Important APIs/data structures
- `iomem_resource_init()` constrains `iomem_resource` to the N64 addressable MMIO range.
- `get_system_type()` returns `"Nintendo 64"`.
- `prom_init()` calls `fw_init_cmdline()`.
- `n64_platform_init()` registers `n64audio`, `n64cart`, `n64joy`, allocates a DMA-safe framebuffer, programs RDP registers with `ntsc_320[]`, and registers a `simple-framebuffer`.
- `plat_mem_setup()` adds 8 MiB to memblock, and `plat_time_init()` sets `mips_hpt_frequency`.

## Control flow
The `arch_initcall()` platform init runs after core init, registering three simple platform devices, allocating aligned framebuffer memory, writing the display configuration table to the RDP, and exposing the framebuffer as a platform resource. Earlier boot hooks initialize command line and memory, while `plat_time_init()` installs a fixed clock estimate.

## Dependencies
Depends on memblock, platform-device and simplefb support, firmware command-line glue, and direct uncached MMIO access to N64 hardware blocks.

## Integration points
This file is effectively the whole board-support package for N64 in the listed subset. It bridges low-level hardware addresses to generic Linux platform devices and framebuffer infrastructure.

## Risks
The hardware programming is very direct and assumes fixed register layouts, clock rate, and 8 MiB memory. Framebuffer allocation and RDP setup failures would affect early display but are not heavily abstracted.

## Test/build signals
`arch_initcall(n64_platform_init)` and static `mips_hpt_frequency` assignment are the main signals. Useful validation requires booting on N64 hardware or an emulator with the expected peripheral model.
