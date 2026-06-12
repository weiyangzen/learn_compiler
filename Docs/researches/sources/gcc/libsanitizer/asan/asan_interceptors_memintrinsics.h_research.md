# Research: sources/gcc/libsanitizer/asan/asan_interceptors_memintrinsics.h

## Purpose
Defines the low-level shadow-checking macros and tiny helper types used by ASan’s string and memory intrinsic interceptors. This header is the core bridge between intercepted byte-oriented APIs and ASan’s poisoned-shadow model.

## Important APIs/data structures
- `QuickCheckForUnpoisonedRegion(uptr beg, uptr size)`: fast-path probe that inspects first/last shadow words before scanning bytes.
- `struct AsanInterceptorContext { const char *interceptor_name; }`: tags reports with the active interceptor.
- `ACCESS_MEMORY_RANGE`, `ASAN_READ_RANGE`, `ASAN_WRITE_RANGE`: macros that check overflow, consult suppressions, and call `ReportGenericError`.
- `RangesOverlap` and `CHECK_RANGES_OVERLAP`: helpers for undefined overlapping string/memory APIs.
- `DECLARE_REAL` declarations for `memcpy`, `memset`, `memmove`.

## Control flow
Callers expand `ASAN_READ_RANGE` or `ASAN_WRITE_RANGE` inline so no extra stack frame is added to reports. The macro first checks for integer overflow in `offset + size`, then attempts `QuickCheckForUnpoisonedRegion`. If that fast path fails, it asks `__asan_region_is_poisoned` for the first bad address, checks named and stack-based suppressions, and finally emits `ReportGenericError`. Overlap checking follows a similar inline path: it detects intersecting ranges, consults suppressions, and reports through `ReportStringFunctionMemoryRangesOverlap`.

## Dependencies
- `asan_interface_internal.h`, `asan_internal.h`, and `asan_mapping.h` for shadow mapping and runtime APIs.
- Suppression helpers such as `IsInterceptorSuppressed`, `HaveStackTraceBasedSuppressions`, and `IsStackTraceSuppressed`.
- Reporting functions from `asan_report.cpp`.

## Integration points
- Included by `asan_interceptors.cpp` and `asan_interceptors_memintrinsics.cpp`.
- The macros are the immediate mechanism through which intercepted libc APIs become ASan error reports.
- Fast-path logic depends on `AddressIsPoisoned` and `MEM_TO_SHADOW`, tying it directly to `asan_mapping.h`.

## Risks
- Macro-based inlining improves report quality but makes the code easy to misuse and difficult to debug.
- `QuickCheckForUnpoisonedRegion` assumes redzones are at least 16 bytes and only handles small regions, so correctness rests on falling back cleanly.
- Suppression handling is conditional on having a context object; callers passing `nullptr` intentionally lose named-interceptor suppression.

## Test/build signals
- The header is performance-sensitive and intended to avoid extra frames, which is a strong signal that benchmark and report-shape regressions matter here.
- Compile-time expansion in many interceptors means syntax or type issues surface broadly across sanitizer builds.
