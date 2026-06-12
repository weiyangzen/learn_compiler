# Research: sources/linux/arch/arm/mm/copypage-v4wt.c

## Purpose
- Provides ARMv4 write-through cache specific high-level page copy/clear helpers and exports them through the architecture user-page function table.

## Important APIs/Data Structures
- `v4wt_copy_user_page` backend symbol.
- `v4wt_copy_user_highpage`, `v4wt_clear_user_highpage`.
- `struct cpu_user_fns v4wt_user_fns`.

## Control Flow
- The code maps source and/or destination pages with atomic kmap, calls the v4wt backend routine, then unmaps.
- No policy logic lives here; it is an adapter between generic MM callers and the write-through CPU-specific page primitive.

## Dependencies
- Relies on highmem mapping helpers and the architecture `cpu_user_fns` ABI.
- Depends on separate low-level v4wt copy/clear implementations.

## Integration Points
- Selected when the ARM build targets v4 write-through cache hardware.
- Used from the same user-page population paths as other `copypage-*` backends.

## Risks
- The risk surface is mostly contract and calling-context related: the wrapper must remain atomic and backend-compatible.
- Wrong backend selection at build time would manifest only on the affected CPU variant.

## Test/Build Signals
- Build coverage depends on the ARMv4WT configuration path.
- Runtime issues appear as page population corruption or stale cache state after copy/clear.
