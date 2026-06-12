# Research: sources/linux/arch/powerpc/mm/book3s64/pkeys.c

## Purpose
Implements PowerPC storage-key and protection-key policy for Book3S64. It discovers hardware support, reserves architecture-specific keys, initializes AMR or IAMR or UAMOR defaults, supports execute-only mappings, and exposes runtime permission checks used by page-fault and VMA permission paths.

## Important APIs/Data Structures
- Early setup: `scan_pkey_feature()` and `pkey_early_init_devtree()`.
- Kernel hardening hooks: `setup_kuep()` and `setup_kuap()`.
- Per-mm setup and duplication: `pkey_mm_init()` and `arch_dup_pkeys()`.
- User-facing access controls: `__arch_set_user_pkey_access()`, `execute_only_pkey()`, `__arch_override_mprotect_pkey()`, `arch_pte_access_permitted()`, `arch_vma_access_permitted()`.
- Key policy state: `num_pkey`, `reserved_allocation_mask`, `initial_allocation_mask`, `default_amr`, `default_iamr`, `default_uamor`.

## Control Flow
Boot-time setup scans CPU nodes for storage-key support and short-circuits entirely for radix mode, because this file only enables pkeys for hash translation. When supported, it computes the usable key count, reserves architecture or OS-owned keys, programs default AMR or IAMR or UAMOR values, and records the execute-only key when available. New address spaces then inherit `initial_allocation_mask` and execute-only metadata via `pkey_mm_init()`. At runtime, `__arch_set_user_pkey_access()` updates thread AMR and IAMR bits after validating that UAMOR allows the change, while the `arch_*_access_permitted()` helpers read current thread register state to enforce per-key access for faults or VMA queries.

## Dependencies
- `mmu_context.c` calls `pkey_mm_init()` for new contexts.
- `pgtable.c` uses pkey conversion helpers indirectly through `vm_get_page_prot()`.
- Hash fault handling in `hash_utils.c` can set `HPTE_USE_KERNEL_KEY`, so this file's default key model participates in access semantics even when it is not on the immediate call path.

## Integration Points
- KUEP and KUAP setup modifies CPU MMU feature bits and runtime registers used by broader kernel hardening flows.
- Execute-only protection works by steering plain `mprotect(PROT_EXEC)` requests to a reserved pkey rather than by relying only on generic VM flags.
- The exported `default_amr` state and per-thread permission checks give other code a stable interface into the architecture's storage-key policy.

## Risks
- Support is explicitly disabled for radix translation, so callers must not assume pkeys are universally available on Book3S64.
- The code mixes architectural reservations, Linux ABI limitations, and hardening features such as KUAP or KUEP; a wrong reservation decision can break user allocation or kernel protections.
- Permission enforcement only applies reliably to the current thread and non-foreign VMAs because AMR or IAMR state for other threads is not directly available.

## Test/Build Signals
- `pkey_early_init_devtree()` logs when pkeys are enabled and with what maximum key count.
- `default_amr` is exported, and several public helpers become active only under `CONFIG_PPC_MEM_KEYS`.
- Build- and runtime-surface changes depend on `CONFIG_PPC_MEM_KEYS`, `CONFIG_PPC_KUEP`, `CONFIG_PPC_KUAP`, page-size mode, and whether early radix mode is enabled.
