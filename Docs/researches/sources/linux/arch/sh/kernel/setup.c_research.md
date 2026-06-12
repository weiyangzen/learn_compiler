# Research: sources/linux/arch/sh/kernel/setup.c

## Purpose
Central SH architecture setup file. It owns core exported machine state such as cpu_data, sh_mv, and memory range globals, parses early parameters, sanitizes initrd and memory layout, performs architecture setup, and finalizes CPU-specific initialization.

## Important APIs/Data Structures
- Key functions: `early_parse_mem()`, `check_for_initrd()`, `calibrate_delay()`, `__add_active_range()`, `plat_early_device_setup()`, `sh_fdt_init()`, `setup_arch()`, `generic_mode_pins()`
- Exported symbols: `cpu_data`, `sh_mv`, `memory_start`, `memory_end`

## Control Flow
Early boot parses `mem=` via early_param, records the command line, limits and reserves memory, validates an initrd, and calibrates delay loops from the CPU clock if generic calibration is disabled. __add_active_range() publishes system RAM resources, while setup_arch() orchestrates memblock, CPU, machine-vector, device-tree, and platform-specific boot steps. arch_cpu_finalize_init() later selects the idle routine and finalizes CPU feature-dependent state.

## Dependencies
- Included headers indicate dependencies on `linux/ioport.h`, `linux/init.h`, `linux/initrd.h`, `linux/console.h`, `linux/root_dev.h`, `linux/utsname.h`, `linux/nodemask.h`, `linux/cpu.h`, `linux/pfn.h`, `linux/fs.h`.
- Boot-time parameter parsing is exposed through `mem` -> `early_parse_mem`.

## Integration Points
This file is the main nexus between boot loaders/DT, memblock/resource management, clock framework, SMP setup, early platform devices, machvec selection, crashkernel, and exported arch globals consumed throughout SH code.

## Risks
It runs before most subsystems are available and it publishes global invariants that nearly every other SH file assumes. Errors in memory bounds, initrd reservation, CPU clocking, or machine setup have architecture-wide consequences.

## Test/Build Signals
- Build signals include multiple exported globals and the early_param hook. Runtime signals are successful boot progression through memory setup, initrd detection, CPU identification, and later arrival at a stable idle routine and platform configuration.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.
