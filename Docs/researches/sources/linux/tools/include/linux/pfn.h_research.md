# Research: sources/linux/tools/include/linux/pfn.h

## Purpose

`pfn.h` supplies page-frame-number conversion helpers for Linux tools code. It lets host-side code express kernel-style address/page conversions without depending on the full kernel memory-management headers.

## Important APIs/Data Structures

The API is four macros: `PFN_UP(x)` rounds a byte address or size up to pages, `PFN_DOWN(x)` truncates to pages, `PFN_PHYS(x)` converts a PFN back to a physical address, and `PHYS_PFN(x)` converts a physical address to an unsigned long PFN. `PFN_PHYS()` casts through `phys_addr_t`.

## Control Flow

There is no runtime branching. The macros expand to arithmetic shifts using `PAGE_SIZE` and `PAGE_SHIFT`; callers are responsible for passing expressions with suitable integer width and side-effect safety.

## Dependencies

The header includes `<linux/mm.h>` for `PAGE_SIZE`, `PAGE_SHIFT`, and related memory definitions. It also relies on `phys_addr_t`, supplied by the tools Linux type layer.

## Integration Points

PFN conversions integrate tools that inspect page tables, memory maps, perf address ranges, or kernel-like binary data. They provide the same vocabulary as kernel code, which makes copied or shared algorithms easier to build in tools.

## Risks

The macros evaluate their argument directly, so side-effecting arguments should be avoided. Overflow is possible in `PFN_UP(x)` if `x + PAGE_SIZE - 1` exceeds the type width, and truncation in `PHYS_PFN()` can matter on hosts where `unsigned long` is narrower than the physical address representation.

## Test/Build Signals

Useful signals are compile coverage under the tools include path and unit-style checks around boundary values: zero, one byte below a page, exactly one page, one byte above a page, and high physical addresses for 32-bit and 64-bit configurations.
