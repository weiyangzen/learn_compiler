# Research: sources/linux/arch/loongarch/kernel/setup.c

## Purpose
Coordinates LoongArch early architecture setup: firmware argument capture, command-line construction, platform/firmware discovery, memory reservation, resource publication, NUMA and SMP prework, and late early-boot subsystem initialization.

## Important APIs/data structures
- `setup_arch(char **cmdline_p)` is the main architecture bootstrap entry.
- Global firmware arguments `fw_arg0..fw_arg2`, `cpu_data[]`, and board info `b_info`.
- Early parameter hooks `setup_writecombine()` and `early_parse_mem()`.
- Helpers such as `platform_init()`, `arch_mem_init()`, `resource_init()`, and `bootcmdline_init()`.

## Control flow
- `setup_arch()` probes the boot CPU, initializes unwinding/environment/EFI, performs early FDT parsing, populates memblock state, initializes page tables, builds the final boot command line, parses early params, and reserves initrd memory.
- `platform_init()` reserves vmcore/crashkernel ranges, initializes ACPI/FDT reserved memory, sets up NUMA, parses DMI/SMBIOS, logs BIOS information, and initializes EFI runtime support.
- `arch_mem_init()` recalculates PFN limits, honors `mem=` overrides, ensures kernel sections are in memblock RAM, initializes SWIOTLB and CMA, reserves hibernation nosave ranges, dumps memblock state, and runs early memory tests.
- `resource_init()` converts memblock memory into `iomem_resource` children and nests kernel code/data/bss resources inside the appropriate System RAM resources.
- Initcalls later reserve ISA legacy PIO ranges and split reserved memblock regions out of the published RAM resources.

## Dependencies
- EFI, ACPI, DMI, device tree, memblock, crash dump, SWIOTLB, DMA/CMA, NUMA, and CPU probing code.
- `mem.c`, `numa.c`, `time.c`, `smp.c`, and `traps.c` all rely on state seeded here.

## Integration points
- Central meeting point for firmware handoff (`bootinfo`), memory discovery, platform description, and architecture feature enablement.
- Calls `jump_label_init()` after resources are established so paravirtual static keys can be used.
- On SMP builds, invokes `plat_smp_setup()` and pre-fills possible CPU maps before generic SMP bring-up continues.

## Risks
- Ordering is critical; for example command-line parsing, memblock mutation, and platform-init reservations all depend on earlier state being valid.
- Multiple firmware-description paths (ACPI vs FDT vs built-in DTB) require careful precedence handling.
- `mem=` handling can replace the discovered RAM map entirely, so mistakes are user-visible and severe.

## Test/build signals
- Early boot logs from BIOS parsing, memblock dumps, crashkernel reservations, ISA range registration, and CPU allow-list computation provide direct observability.
- This file sits on the boot critical path; successful boot on both ACPI and FDT systems is the practical validation.
