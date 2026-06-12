# Research: sources/linux/arch/mips/cavium-octeon/setup.c

## Purpose
- Implements the central Octeon architecture bring-up path: boot descriptor parsing, memory discovery, clock/console setup, reboot and halt hooks, kexec integration, DT selection, EDAC registration, and fallback I/O-port initialization.
- Acts as the main bridge from Octeon bootloader state into standard MIPS Linux boot conventions.

## Important APIs and Data Structures
- Core globals include `octeon_bootinfo`, `octeon_boot_desc_ptr`, `octeon_reserve32_memory`, `octeon_should_swizzle_table`, and the cached I/O clock rate exposed via `octeon_get_io_clock_rate()`.
- Major entry points are `prom_init()`, `plat_mem_setup()`, `device_tree_init()`, `prom_putchar()`, `prom_free_prom_memory()`, `fw_init_cmdline()`, and `plat_get_fdt()`.
- Power-management hooks include `octeon_restart()`, `octeon_halt()`, optional kexec callbacks, and helper routines for generic shutdown and crash handling.
- Boot-time device registration paths include `edac_devinit()`, `octeon_no_pci_init()`, and `octeon_no_pci_release()`.

## Control Flow
- `prom_init()` is the earliest high-level entry point: it reads the boot descriptor from `fw_arg3`, initializes Cavium bootmem state, populates `cvmx_sysinfo`, computes clock rates, patches multiplier save/restore snippets, parses command-line arguments, installs reboot/kexec hooks, and finishes with user I/O and SMP setup.
- `plat_mem_setup()` allocates RAM regions from bootmem in ascending chunks, excluding crashkernel space and the PCIe hole guard pages, then converts them into memblock ranges visible to the generic MIPS memory code.
- `device_tree_init()` chooses among appended, bootloader-passed, or built-in DTBs, optionally prunes/fixes them through `octeon-platform.c`, unflattens the chosen tree, and derives the user-visible system type.
- Later initcalls register EDAC platform devices and reserve/release a dummy I/O-port window until PCI code replaces it with real mappings.

## Dependencies
- Depends heavily on Cavium CVMX helpers, MIPS boot hooks, memblock APIs, OF/libfdt support, serial early-printk helpers, and optional kexec/PCI/SMP/EDAC configuration.
- Couples tightly to `octeon-platform.c` for DT mutation and to `smp.c` for secondary CPU handling.

## Integration Points
- Exports bootinfo and clock helpers used across Octeon architecture code and drivers.
- Supplies `_machine_restart`, `_machine_halt`, kexec callbacks, command-line setup, and `initial_boot_params` to the generic MIPS boot flow.
- Registers EDAC helper devices and the dummy I/O-port aperture consumed or replaced by later PCI initialization.

## Risks
- The file mixes early boot, runtime power control, memory management, and device-tree policy in one unit, making ordering bugs particularly costly.
- Memory setup depends on bootloader bootmem correctness and on exclusions for crash kernels and PCIe discontinuities; mistakes can lead to overlapping allocations or inaccessible memory.
- The command-line path intentionally reparses some parameters such as `crashkernel=` before generic parsing; divergence from later parsing logic can create inconsistent runtime state.

## Test/Build Signals
- Contains core entry points and multiple initcall levels (`device_initcall`, `core_initcall`, `late_initcall`), so successful full-system boot is the primary validation.
- Useful signals include correct console selection, realistic `mips_hpt_frequency`, successful memblock population, DT selection logs, EDAC device registration, and orderly restart/halt behavior.
