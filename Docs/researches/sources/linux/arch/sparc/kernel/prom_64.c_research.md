# Research: sources/linux/arch/sparc/kernel/prom_64.c

## Purpose
This file implements SPARC64-specific PROM/Open Firmware support for early boot memory allocation, OF node path construction across several bus types, CPU discovery and cache/property population, and console discovery.

## Important APIs/Data Structures
- `prom_early_alloc()`: allocator for PROM/OF setup.
- Path builders for `sun4v`, `sun4u`, `sbus`, `pci`, `upa`, `virtual-devices`, `ebus`, `i2c`, `usb`, and `firewire`.
- CPU helpers: `arch_find_n_match_cpu_physical_id()`, `of_find_node_by_cpuid()`, `of_populate_present_mask()`, `of_fill_in_cpu_data()`.
- Console helper: `of_console_init()`.
- Internal iterator pattern: `of_iterate_over_cpus()` with callbacks such as `record_one_cpu()` and `fill_in_one_cpu()`.

## Control Flow
`prom_early_alloc()` uses `memblock_alloc()` and halts PROM on allocation failure. Path construction chooses a naming scheme from the parent bus type, then falls back to platform naming using either `sun4v_path_component()` or `sun4u_path_component()` depending on `tlb_type`. CPU matching first interprets physical IDs from either `reg` on hypervisor systems or `upa-portid`/`portid`/`cpuid` elsewhere. `of_iterate_over_cpus()` walks all `cpu` nodes, validates IDs, and dispatches callback-specific work. `of_populate_present_mask()` records present and possible CPUs for non-hypervisor systems; `of_fill_in_cpu_data()` reads clock and cache properties, derives core/proc IDs, and finalizes sibling/core maps. `of_console_init()` obtains the stdout path and package handle directly from PROM instance APIs, validates that the node is display or serial, and publishes `of_console_path`, `of_console_options`, and `of_console_device`.

## Dependencies
- OF and PROM helpers from `linux/of.h`, `asm/prom.h`, and `asm/oplib.h`.
- CPU topology data structures from `asm/cpudata.h` and SMP helpers like `smp_fill_in_sib_core_maps()`.
- MMU/platform state such as `tlb_type`, `sun4v_chip_type`, and `real_hard_smp_processor_id()`.

## Integration Points
`prom_common.c` depends on this file for the 64-bit implementations of `build_path_component()` and `of_console_init()`. `setup_64.c` and early CPU boot rely on populated `cpu_data()` entries and present/possible masks before later per-CPU initialization. `prom_irqtrans.c` complements this file by assigning IRQ translation logic to OF nodes after the tree is built.

## Risks
The file trusts firmware properties extensively. Missing `reg`, `portid`, or cache properties trigger either warnings or PROM halts depending on the path, and mismatches between hypervisor and non-hypervisor expectations could scramble CPU topology. Some comments explicitly note imperfect address formatting for buses like I2C, which is a maintainability risk if firmware conventions change.

## Test/Build Signals
There are no dedicated tests. Runtime signals include the PROM stdout log line, sane CPU present-mask population, populated `cpu_data()` cache fields, and the ability to map physical CPU IDs back to OF nodes. Build signals include heavy dependence on `CONFIG_SMP` and hypervisor-aware code paths.
