# Research: sources/linux/arch/arm/mm/copypage-xscale.c

## Purpose
- Implements the classic XScale mini-cache user-page copy strategy, using a temporary minicache alias to reduce main-cache pollution during page fills.

## Important APIs/Data Structures
- `minicache_pgprot`, `mc_copy_user_page`, `xscale_mc_copy_user_highpage`, and `xscale_mc_clear_user_highpage`.
- `struct cpu_user_fns xscale_mc_user_fns` and the shared alias-locking scheme.
- `mm.h` helpers such as `set_top_pte` and the `COPYPAGE_MINICACHE` slot.

## Control Flow
- The copy path creates a temporary minicache alias for the destination page, copies through that alias, flushes related TLB/cache state, then tears the alias down.
- The clear path zeroes the mapped page directly, but still runs inside the CPU-specific user-page backend contract.
- Locking serializes use of the global minicache alias address so concurrent callers cannot overlap the temporary mapping.

## Dependencies
- Relies on `mm.h`, TLB/cache flush helpers, folio/page helpers, and highmem support.
- Depends on XScale cache semantics that make the minicache alias beneficial.

## Integration Points
- Used on XScale-class ARM cores where mini-dcache support exists.
- Interacts with generic user-page fault population and any code path that clears fresh user pages.

## Risks
- The alias slot is shared global state and must be updated with exact flush ordering.
- Wrong page attributes or missing TLB invalidation around the alias mapping can create stale-data bugs that only appear under cache pressure.

## Test/Build Signals
- Compile signals follow XScale support enablement.
- Runtime signals include copy-on-write corruption, stale executable text, or cache alias anomalies on XScale hardware.
