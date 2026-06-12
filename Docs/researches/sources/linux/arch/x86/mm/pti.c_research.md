# Research: sources/linux/arch/x86/mm/pti.c

## Purpose
This file implements x86 page-table isolation (PTI/KPTI). It decides whether PTI should be enabled, builds the user-visible shadow copy of selected kernel mappings, and finalizes those mappings after the kernel image becomes read-only/NX.

## Important APIs/data structures
- Boot policy: `pti_check_boottime_disable()`, `pti_parse_cmdline()`, `pti_parse_cmdline_nopti()`.
- Shadow-page-table helpers: `__pti_set_user_pgtbl()`, `pti_user_pagetable_walk_p4d()`, `pti_user_pagetable_walk_pmd()`, `pti_user_pagetable_walk_pte()`.
- Cloning helpers: `pti_clone_pgtable()`, `pti_clone_user_shared()`, `pti_clone_entry_text()`, `pti_clone_kernel_text()`, `pti_setup_vsyscall()`, `pti_setup_espfix64()`.
- Lifecycle APIs: `pti_init()` and `pti_finalize()`.
- `enum pti_mode` and `enum pti_clone_level` steer policy and clone granularity.

## Control flow
- Early command-line parsing sets `pti_mode`; `pti_check_boottime_disable()` then combines that with CPU bug/hypervisor state to decide whether to expose `X86_FEATURE_PTI`.
- `pti_init()` runs during early boot: it clones CPU-entry-area and other shared mappings into the user shadow tables, clears `_PAGE_GLOBAL` from the kernel image, clones entry text, and sets up espfix/vsyscall coverage.
- `__pti_set_user_pgtbl()` mirrors top-level PGD changes into the user shadow and enforces NX on user mappings in the kernel page tables.
- `pti_finalize()` reruns entry-text cloning after `free_initmem()` and `mark_readonly()`, then optionally clones a safe subset of kernel text/rodata back as global mappings for performance.

## Dependencies
- Depends on x86 CPU bug detection, PTI feature bits, paging primitives, and the `set_memory_*` APIs from `set_memory.c`.
- Uses CR3/PCID/TLB semantics indirectly through the broader MMU context and TLB code.
- Needs arch layout symbols such as `__entry_text_start`, `__end_rodata_aligned`, `CPU_ENTRY_AREA_BASE`, and `ESPFIX_BASE_ADDR`.

## Integration points
- `tlb.c` consumes PTI-related PCID layout rules and dual user/kernel flush behavior.
- `pgtable.c` preallocates user-side PMDs for PTI in PAE configurations.
- `set_memory_nonglobal()` and `set_memory_global()` from `set_memory.c` are essential to the “global vs nonglobal kernel image” policy here.

## Risks
- PTI correctness relies on keeping kernel and user shadow tables synchronized at the right granularity without accidentally exposing too much kernel mapping.
- The late clone path handles PMD-to-PTE splits after readonly/NX changes; missing that case would leave stale permissions in the shadow tables.
- Performance/security tradeoffs around global kernel text are hardware- and configuration-sensitive.

## Test/build signals
- Kernel log messages with prefix `Kernel/User page tables isolation:` show why PTI was enabled or disabled.
- `debug_checkwx_user()` at finalize time is a valuable postcondition check for shadow mappings.
- No local selftests are present; validation is mostly boot/runtime behavior on PTI-capable systems.
