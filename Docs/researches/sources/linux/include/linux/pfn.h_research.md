# Research: sources/linux/include/linux/pfn.h

## Purpose
Defines basic page-frame-number conversion and alignment macros shared by memory-management code.

## Important APIs/Data Structures
Macros include `PFN_ALIGN(x)`, `PFN_UP(x)`, `PFN_DOWN(x)`, `PFN_PHYS(x)`, and `PHYS_PFN(x)`. There are no structs or functions.

## Control Flow
There is no runtime control flow. The macros convert byte addresses or sizes to page frame numbers and back using `PAGE_SIZE`, `PAGE_MASK`, and `PAGE_SHIFT`.

## Dependencies
Includes `linux/types.h` outside assembly. It requires page-size constants and `phys_addr_t` from the architecture or memory-management headers.

## Integration Points
Used throughout boot, allocator, MMU, memory hotplug, and physical-address handling code to keep PFN math consistent.

## Risks
`PFN_UP()` evaluates `x` in arithmetic without an explicit cast until shifting, so callers should pass integer expressions with adequate width. Overflow can occur when aligning values near the address limit. Semantics depend entirely on page-size constants.

## Test/Build Signals
Build tests should include C and assembly consumers. Unit-style checks can verify round-trip conversions and boundary cases at page-aligned and unaligned addresses.
