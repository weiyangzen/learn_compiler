# Research: sources/linux/arch/arm/mm/copypage-fa.c

## Purpose
- Provides Faraday FA526-specific user-page copy and clear routines that stream a page through cache-maintenance instructions while the page is temporarily mapped into the kernel.

## Important APIs/Data Structures
- `fa_copy_user_page` low-level inline assembly copy loop.
- High-level hooks `fa_copy_user_highpage` and `fa_clear_user_highpage`.
- `struct cpu_user_fns fa_user_fns` exported as the CPU-specific page-copy backend.

## Control Flow
- `fa_copy_user_highpage` kmap-atomically maps source and destination pages, calls the assembly loop, then unmaps both pages.
- The copy loop transfers 32-byte chunks and performs a clean+invalidate on each destination cache line before draining the write buffer.
- `fa_clear_user_highpage` maps the target page, emits zero-filled stores with the same line maintenance pattern, and unmaps the page.

## Dependencies
- Depends on highmem helpers (`kmap_atomic`, `kunmap_atomic`) and the ARM CP15 cache maintenance instructions embedded in inline assembly.
- Uses the `struct cpu_user_fns` ABI consumed by ARM page-fault/copy-user setup code.

## Integration Points
- Selected as the `cpu_user_fns` implementation for FA526-class CPUs during processor setup.
- Used by anonymous/page-cache fault paths when the kernel needs to populate or clear user pages.

## Risks
- These routines rely on exact cache-line sized loops and CP15 side effects; an off-by-one or wrong maintenance opcode produces silent data coherency failures.
- Atomic kmap usage means the code must remain non-sleeping and architecture-specific register clobber lists must stay correct.

## Test/Build Signals
- Build signals come from the FA CPU support selection that pulls this object into the ARM MM build.
- Runtime failures show up as corrupted freshly faulted pages or stale data visible after copy/clear on FA systems.
