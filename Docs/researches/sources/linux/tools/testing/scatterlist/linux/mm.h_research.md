# Research: sources/linux/tools/testing/scatterlist/linux/mm.h

## Purpose
Provides a minimal user-space replacement for selected kernel memory-management APIs needed by the scatterlist test build.

## Important APIs/Data Structures
Defines page constants, alignment macros, `BUG_ON()`, `WARN_ON*()`, page/PFN conversions, `kmalloc()`/`kfree()`, error-pointer helpers, and stubs for kmap, kmemleak, dcache flush, and feature tests.

## Control Flow
Most definitions are macros or inline wrappers mapping kernel concepts to `malloc()`, `free()`, `assert()`, and integer pointer arithmetic. Unsupported mapping APIs assert if called.

## Dependencies
Depends on libc headers for assert, string, stdlib, errno, limits, and stdio. It assumes companion headers define kernel attributes such as `__must_check` and `__force`.

## Integration Points
Included indirectly when compiling the generated user-space copy of `lib/scatterlist.c`.

## Risks
This is a narrow shim, not a complete MM model. Any newly used kernel API may compile but assert at runtime or need a new shim. PFN/page conversions treat pages as synthetic addresses.

## Test/Build Signals
Build failures identify missing kernel compatibility definitions. Runtime assertions flag unsupported code paths.
