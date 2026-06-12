# Research: sources/linux/arch/x86/mm/mmap.c

## Purpose
Implements x86 virtual-address layout policy for `mmap()`: task-size selection, randomization bits, top-down versus legacy base selection, address-hint validation across 47-bit boundaries, and a few architecture-specific physical-mapping safety checks.

## Important APIs/data structures
- `task_size_32bit()` and `task_size_64bit()`.
- Randomization/layout helpers: `arch_mmap_rnd()`, `arch_pick_mmap_layout()`, `get_mmap_base()`.
- Base calculators: `mmap_base()`, `mmap_legacy_base()`, `arch_pick_mmap_base()`.
- Validation/security helpers: `mmap_address_hint_valid()`, `valid_phys_addr_range()`, `valid_mmap_phys_addr_range()`, `pfn_modify_allowed()`.
- Global state: `struct va_alignment va_align`.

## Control flow
Layout selection starts with `mmap_is_legacy()`, which checks process personality and `sysctl_legacy_va_layout`. `arch_pick_mmap_layout()` sets `MMF_TOPDOWN` accordingly, computes the 64-bit and optional compat mmap bases using randomization bits, and stores both modern and legacy bases in `mm_struct`.

`mmap_base()` reserves a stack gap derived from stack rlimit, stack randomization, and guard gap, then clamps that gap into a reasonable range before placing the top-down mmap base. `mmap_address_hint_valid()` rejects hints that wrap the task size and, on systems with 5-level paging, rejects non-fixed hints that would straddle the legacy 47-bit boundary.

`pfn_modify_allowed()` enforces an L1TF mitigation: unprivileged users cannot mark high MMIO PFNs `PROT_NONE` in a way that could be inverted into speculative aliases unless the PFN is real RAM or below the mitigation limit.

## Dependencies
- Process personality and mm flags.
- ASLR entropy via `get_random_long()` and `mmap_rnd_bits`.
- x86 address-space constants such as `TASK_SIZE_MAX`, `DEFAULT_MAP_WINDOW`, `IA32_PAGE_OFFSET`.
- L1TF mitigation helpers and PFN validity checks.

## Integration points
- Called during `mm_struct` setup for new processes.
- Consulted by `/dev/mem`/physical mmap validation paths and by generic mmap code using arch hooks.
- Encodes user-visible address-space layout semantics for both native and compat syscalls.

## Risks
- Small arithmetic changes can alter ASLR entropy or break userspace compatibility, especially around 47-bit/57-bit transitions.
- The L1TF PFN policy is security-sensitive and tied to page-protection inversion semantics.

## Test/build signals
- Config-sensitive to `CONFIG_COMPAT` and arch support for compat mmap bases.
- Runtime validation comes from expected mmap base randomization, correct top-down/legacy behavior, and correct acceptance/rejection of cross-boundary hints on 5-level paging systems.
