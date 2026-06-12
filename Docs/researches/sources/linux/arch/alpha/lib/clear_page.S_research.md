# Research: sources/linux/arch/alpha/lib/clear_page.S

## Purpose
Implements the generic Alpha `clear_page` primitive, zeroing one full page with a simple unrolled store loop.

## Important APIs/Data Structures
- Exported symbol: `clear_page`.
- Uses page-sized loop count `128` quadwords, implying 8-byte stores across a 1024-byte iteration repeated to clear a standard page.

## Control Flow
The routine initializes a loop counter, then repeatedly stores eight zeroed quadwords (`$31`) across a 64-byte block, advances the destination pointer, decrements the counter, and loops until the page is fully zeroed. It returns directly with no exception handling.

## Dependencies
- Linux export support.
- Calling convention expectation that destination arrives in `$16`.

## Integration Points
- Memory-management code uses `clear_page` for page allocator and MM zero-fill operations when the EV6-specific version is not selected.

## Risks
- This is hot-path low-level code; incorrect page size assumptions or calling convention drift would corrupt memory broadly.
- No CPU-specific prefetching/write hints are used, so performance depends on the generic path being selected only where appropriate.

## Test/Build Signals
- Build exports `clear_page`.
- Runtime signals are correct zero-filled pages and absence of memory corruption in allocator/MM users.
