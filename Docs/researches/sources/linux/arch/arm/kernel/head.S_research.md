# Research: sources/linux/arch/arm/kernel/head.S

## Purpose
Implements the main ARM MMU-enabled kernel entry path, including processor detection, ATAG/DT validation, bootstrap page-table construction, MMU enablement, and SMP startup fixups.

## Important APIs/Data Structures
Exports `stext`, `__create_page_tables`, `secondary_startup`, `__secondary_switched`, `__enable_mmu`, `__turn_mmu_on`, `__fixup_smp`, and `fixup_smp`. Uses `swapper_pg_dir`, `kernel_sec_start/end`, `proc_info_list` init callbacks, and the shared boot helpers from `head-common.S`.

## Control Flow
`stext` enters in physical mode, optionally installs the hypervisor stub, identifies the CPU, validates LPAE requirements, derives `PHYS_OFFSET`, vets the ATAG/DT pointer, applies SMP/PV fixups, builds minimal page tables, calls the processor-specific init function, and branches into MMU enablement. `__create_page_tables` zeroes and populates bootstrap translation tables. Secondary CPU paths repeat the processor/MMU setup and then land in `__secondary_switched`.

## Dependencies
Depends on ARM CP15/MMU/domain headers, generated offsets, optional hypervisor and SMP fixup code, and processor info tables from architecture-specific MM code.

## Integration Points
This is the architecture’s primary bridge from bootloader conventions (`r0/r1/r2`) to the virtual-addressed kernel. It hands off to `__mmap_switched` from `head-common.S` once translation is enabled.

## Risks
Any bug here prevents the kernel from reaching C code. Page-table contents, MMU control bits, and relocation assumptions are tightly coupled to linker layout and CPU capabilities.

## Test/Build Signals
Successful boot on supported CPUs, correct MMU enablement, and working secondary CPU bring-up are the main runtime signals. LPAE mismatch errors are intentionally surfaced very early.
