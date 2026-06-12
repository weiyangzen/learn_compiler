# Research: sources/linux/arch/arm/mm/copypage-xsc3.c

## Purpose
- Provides XScale3 mini-cache based user-page copy/clear helpers tailored to the xsc3 cache model and plugs them into the ARM `cpu_user_fns` table.

## Important APIs/Data Structures
- `xsc3_mc_copy_user_page` backend helper.
- `xsc3_mc_copy_user_highpage`, `xsc3_mc_clear_user_highpage`.
- `struct cpu_user_fns xsc3_mc_user_fns`.

## Control Flow
- The wrappers atomically map page(s), call the xsc3-specific mini-cache copy/clear primitive, and unmap afterward.
- The data path is intentionally thin; the xsc3 backend carries the cache-specific optimization and maintenance sequence.

## Dependencies
- Uses highmem mapping helpers and the `cpu_user_fns` ABI.
- Depends on external xsc3 low-level page-copy routines.

## Integration Points
- Selected as the user-page backend on XScale3 systems.
- Feeds the generic fault/copy-user page population logic.

## Risks
- As with other hand-tuned copypage backends, wrapper/backend mismatches create architecture-specific data corruption rather than obvious crashes.
- Atomic mapping context must remain sleep-free and local to the current CPU.

## Test/Build Signals
- Compile-time inclusion follows the xsc3 CPU support configuration.
- Runtime failures appear as wrong data after demand paging or copy-on-write on XScale3 hardware.
