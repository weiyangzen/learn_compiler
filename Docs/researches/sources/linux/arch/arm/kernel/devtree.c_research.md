# Research: sources/linux/arch/arm/kernel/devtree.c

## Purpose
Implements ARM device-tree machine selection and CPU topology extraction for DT-booted systems.

## Important APIs/Data Structures
Key entry points are `arm_dt_init_cpu_maps()`, `arch_match_cpu_phys_id()`, and `setup_machine_fdt()`. Uses linker section `__cpu_method_of_table`, `struct machine_desc`, CPU logical maps, and DT helpers such as `of_flat_dt_match_machine()` and `early_init_dt_scan_nodes()`.

## Control Flow
`setup_machine_fdt()` verifies the incoming blob, matches its `compatible` list against registered machine descriptions, optionally runs `dt_fixup`, scans DT nodes, and updates `__machine_arch_type`. Separately, `arm_dt_init_cpu_maps()` walks `/cpus`, validates MPIDR-based `reg` values, selects SMP ops from per-CPU or `/cpus` `enable-method`, ensures the boot CPU becomes logical CPU0, and overrides the logical map when the DT data is trustworthy.

## Dependencies
Depends on early flattened DT parsing, machine-description registration, SMP operation tables, MPIDR helpers, and memblock-backed early boot infrastructure.

## Integration Points
This file is the handoff from firmware-provided DT data to ARM machine selection, SMP bring-up, interrupt setup, and CPU enumeration used elsewhere in the architecture code.

## Risks
Bad DT CPU `reg` values, duplicate MPIDRs, or unmatched compatibles abort or degrade setup. Early DT matching mistakes select the wrong machine description and can derail the rest of boot.

## Test/Build Signals
Boot logs show unsupported compatible lists, missing boot CPU MPIDR data, and DT-driven machine selection. Correct CPU possible masks and SMP ops are practical validation signals.
