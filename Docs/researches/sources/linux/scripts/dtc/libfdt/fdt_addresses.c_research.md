# Research: sources/linux/scripts/dtc/libfdt/fdt_addresses.c

## Purpose
`fdt_addresses.c` implements helpers for reading address/size cell counts and appending address-range properties in the correct cell encoding.

## Important APIs/Data Structures
- `fdt_address_cells(const void *fdt, int nodeoffset)` reads `#address-cells` with default `2` and rejects zero.
- `fdt_size_cells(const void *fdt, int nodeoffset)` reads `#size-cells` with default `1`.
- `fdt_appendprop_addrrange()` appends an address/size tuple encoded according to a parent node's cell counts.
- Internal `fdt_cells()` validates property length and `FDT_MAX_NCELLS`.

## Control Flow
Cell-count helpers fetch a property with `fdt_getprop()`, validate that it is exactly one `fdt32_t`, convert it to native endian, and apply defaults or error rules. `fdt_appendprop_addrrange()` obtains parent address and size cells, validates whether the supplied 64-bit values fit in one or two cells, stores big-endian values with `fdt32_st()`/`fdt64_st()`, and appends the packed tuple with `fdt_appendprop()`.

## Dependencies
- Includes public and internal libfdt headers.
- Depends on read-only property lookup from `fdt_ro.c` and write-path append logic from `fdt_rw.c`.
- Uses public unaligned-safe store helpers from `libfdt.h`.

## Integration Points
- Used by libfdt clients that construct `reg`, `ranges`, or similar properties without hand-encoding cells.
- Bridges device-tree address conventions to generic property append operations.

## Risks
- The append helper explicitly assumes address and size cell counts are 1 or 2; other valid-looking counts return `FDT_ERR_BADNCELLS`.
- Overflow checks are essential when a 64-bit address/size must fit in 32-bit cells.
- Defaults differ between address and size cells, so callers must pass the correct parent node.

## Test/Build Signals
- Build signal: compiles with libfdt headers and links to `fdt_getprop()`/`fdt_appendprop()`.
- Functional signal: missing cell properties default to 2/1, malformed lengths return `FDT_ERR_BADNCELLS`, and one-cell overflow returns `FDT_ERR_BADVALUE`.
- Encoding signal: appended property length equals `(addr_cells + size_cells) * sizeof(fdt32_t)`.
