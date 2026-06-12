# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/common.cpp

## Purpose
`common.cpp` provides the runtime page-size cache backing declarations from `common.h` when `SCUDO_PAGE_SIZE` is not known at compile time.

## Important APIs/data structures
It defines `PageSizeCached`, `PageSizeLogCached`, and `getPageSizeSlow()`. The slow path calls platform-specific `getPageSize()`, checks that it is nonzero, computes `getLog2(PageSizeCached)`, and returns the cached size.

## Control flow
When callers invoke `getPageSizeCached()` or `getPageSizeLogCached()` before the globals are initialized, those inline functions call `getPageSizeSlow()`. Scudo expects this path to run during allocator initialization before concurrent allocator use.

## Dependencies
The file includes `common.h`, `atomic_helpers.h`, and `string_utils.h`; its actual external dependency is the platform implementation of `getPageSize()` declared in `common.h` and defined in platform files such as `linux.cpp` or `fuchsia.cpp`.

## Integration points
Page size feeds allocator alignment, primary region release decisions, memory-map rounding, ring-buffer allocation, MTE end markers, and platform page release. The cached log avoids repeated syscall or libc calls in allocator hot paths.

## Risks
The source comment notes a race if multiple threads initialize cached values simultaneously, so initialization order matters. A non-power-of-two page size would fail through `getLog2` assertions.

## Test/build signals
Builds with a compile-time `SCUDO_PAGE_SIZE` bypass this file’s globals. Runtime-page-size builds validate it indirectly through allocator initialization and any tests that call mapping, release-to-OS, or size-class allocation.
