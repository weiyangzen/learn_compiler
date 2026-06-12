# Research: sources/linux/arch/powerpc/include/asm/book3s/64/mmu.h

## Purpose
Top-level PPC64 Book3S MMU definition header that unifies hash and radix translation concerns. It defines page-size metadata, process/partition table formats, mm context layout, and early MMU initialization dispatch.

## Important APIs/Data Structures
Important data structures are `struct mmu_psize_def`, `struct prtb_entry`, `struct patb_entry`, and `mm_context_t`. Key APIs include context accessors like `mm_ctx_user_psize()` and `slice_mask_for_size()`, global variables such as `mmu_psize_defs`, `mmu_pid_bits`, and `mmu_virtual_psize`, plus init/dispatch helpers `mmu_early_init_devtree()`, `early_init_mmu()`, `early_init_mmu_secondary()`, `setup_initial_memory_limit()`, and `radix_init_pseries()`.

## Control Flow
Compile-time and runtime mode checks split behavior between hash and radix. The header exposes accessors into `hash_context` when hash mode is built, while early init helpers choose `hash__*` or `radix__*` implementations based on `radix_enabled()` / `early_radix_enabled()`.

## Dependencies
Depends on page definitions, the hash-specific MMU header, optional pkey and pseries features, cpumask support, and many external init implementations. It is highly config-sensitive because it must describe both translation modes and many platform options.

## Integration Points
Sits above `mmu-hash.h` and below most PPC64 MM and platform code. Process address-space setup, CPU hotplug context tracking, pkey setup, and early boot all route through definitions here.

## Risks
Because it merges hash and radix worlds, mismatched assumptions about active mode or context layout can cause very deep bugs. The `mm_context_t` structure also accumulates many responsibilities, making ABI/layout drift risky for low-level users.

## Test/Build Signals
Build signals are successful PPC64 MMU compilation across hash-only, radix-only, and mixed-capability configs. Runtime signals include early boot success, correct process table setup, and stable context management across CPUs.
