# Research: sources/linux/arch/alpha/mm/init.c

## Purpose
Bootstraps Alpha memory-management state by allocating/seeding PGDs, switching from firmware mappings to the kernel system map, constructing early vmalloc and SRM console mappings, and publishing protection-map state for generic VM code.

## Important APIs/Data Structures
- This file is primarily internal plumbing, so its important interface is the object or header contract itself.

## Control Flow
`pgd_alloc()` clones kernel-side PGD state and installs the self-referential VPTB entry. `switch_to_system_map()` zeros `swapper_pg_dir`, installs the kernel VPTB, reloads the PCB, and snapshots the original console PCB for reboot handoff. `callback_init()` discovers the console remap block, performs SRM fixups, allocates early page tables, registers VM space for the console mapping, and returns the advanced `kernel_end` pointer for later boot stages.

## Dependencies
- Header dependencies: `linux/pagemap.h`, `linux/signal.h`, `linux/sched.h`, `linux/kernel.h`, `linux/errno.h`, and `linux/string.h`.
- Local source inclusion: `../kernel/proto.h`.
- Configuration coupling: `CONFIG_ALPHA_LARGE_VMALLOC`, `CONFIG_ALPHA_GENERIC`, and `CONFIG_ALPHA_SRM`.

## Integration Points
The file links early Alpha boot code, HWRPB/SRM console state, generic memblock and VM registration, and later reboot handling through `srm_paging_stop()`. The `DECLARE_VM_GET_PAGE_PROT` table is the hand-off point to generic Linux page-protection logic.

## Risks
- The implementation is architecture-specific and often interacts with low-level CPU state, so portability and maintainability are weaker than in generic C helpers.
- Error and corner-case paths are security- and stability-sensitive here: a bug can manifest as silent corruption, incorrect signal delivery, or hard crashes very early in boot or fault handling.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ALPHA_LARGE_VMALLOC`, `CONFIG_ALPHA_GENERIC`, and `CONFIG_ALPHA_SRM`.
- Source composition signal: the object text is assembled from `../kernel/proto.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
