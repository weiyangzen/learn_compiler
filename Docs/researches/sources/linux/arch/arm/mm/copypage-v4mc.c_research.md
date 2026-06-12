# Research: sources/linux/arch/arm/mm/copypage-v4mc.c

## Purpose
- Implements ARMv4 mini-cache based user-page copy/clear helpers that avoid thrashing the main data cache by remapping the destination page through a minicache alias.

## Important APIs/Data Structures
- `minicache_pgprot` describing the special mini-cache PTE attributes.
- `mc_copy_user_page`, `v4_mc_copy_user_highpage`, and `v4_mc_clear_user_highpage`.
- `struct cpu_user_fns v4_mc_user_fns` and the `minicache_lock` protecting the temporary alias mapping.

## Control Flow
- The wrapper locates the destination folio and computes a dedicated alias virtual address in the `COPYPAGE_MINICACHE` slot.
- Under `minicache_lock`, it installs a temporary top-level PTE for the destination page with mini-cache attributes, flushes relevant TLB state, copies from the source mapping into the alias, then removes the alias.
- Clear operations map the page atomically and zero the page directly without the alias copy path.

## Dependencies
- Uses `mm.h` helpers like `set_top_pte`/`COPYPAGE_MINICACHE` together with TLB/cache flush helpers from `asm/tlbflush.h` and `asm/cacheflush.h`.
- Depends on folio/page helpers, highmem, and pagemap interfaces.

## Integration Points
- Chosen for SA11x0/XScale-style mini-dcache systems that need a special page-copy strategy.
- Participates in page-fault population where copy speed and main-cache pollution matter.

## Risks
- The temporary alias mapping is global state; incorrect locking or failure to clear the top PTE can poison unrelated fault handling.
- Mini-cache attribute mismatches can create aliasing bugs that are extremely architecture-specific and hard to debug.

## Test/Build Signals
- Build-time signals include dependency on the classic ARMv4 mini-cache configuration path.
- Runtime problems show up as wrong data after copy-on-write or random cache alias corruption on mini-cache CPUs.
