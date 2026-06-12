# Research: sources/linux/arch/x86/mm/pat/memtype.c

## Purpose
This is the central x86 PAT policy engine. It initializes PAT MSR state, translates PAT slots into Linux cache modes, arbitrates memory-type reservations for RAM and non-RAM PFN ranges, synchronizes kernel identity mappings with those reservations, and exposes debugfs visibility into tracked memtypes.

## Important APIs/data structures
- Initialization: `pat_bp_init()`, `pat_cpu_init()`, `pat_enabled()`, `pat_disable()`.
- Reservation/freeing: `memtype_reserve()`, `memtype_free()`, `memtype_reserve_io()`, `memtype_free_io()`, `arch_io_reserve_memtype_wc()`, `arch_io_free_memtype_wc()`.
- Mapping helpers: `phys_mem_access_prot()`, `phys_mem_access_prot_allowed()`, `memtype_kernel_map_sync()`, `pfnmap_track()`, `pfnmap_untrack()`, `pfnmap_setup_cachemode()`.
- RAM tracking uses page flags via `get_page_memtype()` and `set_page_memtype()`.
- Non-RAM tracking uses `struct memtype` and the `memtype_*` hooks declared in `memtype.h`.
- Synchronization is via `memtype_lock`.

## Control flow
- Boot setup calls `pat_bp_init()` to determine the effective PAT table, handle firmware-disabled or CPU-quirky cases, and populate the cachemode translation tables.
- Secondary CPUs call `pat_cpu_init()` to program `MSR_IA32_CR_PAT` and flush TLBs.
- Reservation requests enter `memtype_reserve()`, which sanitizes addresses, short-circuits untracked ranges, intersects requests with MTRR policy, classifies the range as RAM vs non-RAM, then either marks per-page RAM state or inserts a `struct memtype` entry.
- Release paths mirror that logic in `memtype_free()`.
- Higher-level mapping APIs reuse the reservation layer, validate compatibility, and call `memtype_kernel_map_sync()` to keep the direct map coherent.
- Optional debugfs support walks the tracked memtype set with seq_file callbacks.

## Dependencies
- PAT/MSR setup depends on CPU feature flags, `wrmsrq()/rdmsrq()`, and cachemode translation helpers.
- MTRR interactions use `mtrr_type_lookup()` and `is_new_memtype_allowed()`.
- Non-RAM interval tracking depends on `memtype_check_insert()`, `memtype_erase()`, `memtype_lookup()`, and `memtype_copy_nth_element()`, which come from `memtype_interval.c` when PAT is enabled.
- Direct-map synchronization depends on `ioremap_change_attr()` from `set_memory.c`.

## Integration points
- `set_memory.c` consults this file before changing page cache attributes and releases reservations when restoring WB.
- `/dev/mem`, IO remapping, KVM, and pfnmap users all flow through reservation and protection helpers here.
- `memtype.h` defines the shared `struct memtype` contract used by this file and `memtype_interval.c`.

## Risks
- PAT, MTRR, and direct-map aliasing rules are subtle; incorrect compatibility handling can cause cache incoherency or corrupted device mappings.
- RAM memtype tracking only supports a restricted subset of cache modes and does not refcount multiple mappings.
- The code has many conditional paths for firmware-disabled PAT, Xen PV, old Intel errata, and ISA legacy holes; regressions can be hardware-specific.

## Test/build signals
- Runtime logs report PAT configuration and disable reasons, e.g. `x86/PAT: Configuration [0-7]: ...`.
- `pat_memtype_list` debugfs output is the main introspection signal when `CONFIG_DEBUG_FS` and `CONFIG_X86_PAT` are enabled.
- Build-time linkage to interval tracking depends on `pat/Makefile` and `CONFIG_X86_PAT`.
