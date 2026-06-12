# Research: sources/linux/arch/s390/include/asm/physmem_info.h

## Purpose
Defines the boot-time physical-memory discovery record for s390, including online ranges, reserved ranges, usable limits, and provenance metadata.

## Important APIs/data structures
Important types are `enum physmem_info_source`, `struct physmem_range`, `enum reserved_range_type`, `struct reserved_range`, and `struct physmem_info`. Important helpers/macros include `add_physmem_online_range()`, `__get_physmem_range()`, `for_each_physmem_usable_range`, `for_each_physmem_online_range`, `for_each_physmem_reserved_type_range`, `for_each_physmem_reserved_range`, `get_physmem_info_source()`, and `get_rr_type_name()`.

## Control flow
The file supports an iterator-style flow: boot code populates `physmem_info`, then later initialization walks online or reserved ranges through the provided macros, optionally respecting a usable-memory ceiling. Reserved ranges can form linked chains via physical pointers converted back with `__va()`.

## Dependencies
Depends on `asm/page.h` for page size and `__va()` translation. The structure layout is optimized to fit many inline ranges inside one page.

## Integration points
Used by early memory detection, reserved-memory accounting, crash/initrd/kernel image reservation tracking, and any later code that needs a canonical list of usable or reserved physical memory segments.

## Risks
This data is consumed early and broadly, so wrong range counts, bad usable-limit clipping, or chain pointer mistakes can distort all later memory setup. The linked reserved-range extension is especially sensitive because it mixes physical storage with virtual access macros.

## Test/build signals
Signals come from correct early-memory discovery and reservation behavior across different boot methods and machine environments. Debug output using source/type name helpers can also validate population quality.
