# Research: sources/linux/arch/xtensa/include/asm/shmparam.h

## Purpose
- Defines the shared-memory low-boundary alignment (`SHMLBA`) needed to keep Xtensa cache aliasing rules safe.

## Important APIs/Data Structures
- `SHMLBA`, computed from `PAGE_SIZE` and `DCACHE_WAY_SIZE`.

## Control Flow
- At compile time it chooses page size or cache-way size depending on which one is stricter for alias avoidance.

## Dependencies
- Assumes cache geometry macros are already available from Xtensa page/cache headers included transitively by users.

## Integration Points
- Used by SysV shared-memory and mmap-related code that aligns user mappings to arch-specific cache constraints.

## Risks
- An undersized value can reintroduce hard-to-debug aliasing corruption in shared mappings.

## Test/Build Signals
- Runtime signal is stable shared-memory behavior on configurations with D-cache aliasing pressure.
