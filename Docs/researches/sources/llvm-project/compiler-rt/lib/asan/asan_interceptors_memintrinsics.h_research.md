# Research: sources/llvm-project/compiler-rt/lib/asan/asan_interceptors_memintrinsics.h

## Purpose
This header provides common helpers for ASan memory intrinsic and string interceptor range validation.

## Important APIs/Data Structures
It declares real `memcpy`, `memset`, and `memmove`, defines `AsanInterceptorContext`, `QuickCheckForUnpoisonedRegion`, `ACCESS_MEMORY_RANGE`, `ASAN_READ_RANGE`, `ASAN_WRITE_RANGE`, `RangesOverlap`, and `CHECK_RANGES_OVERLAP`.

## Control Flow
`QuickCheckForUnpoisonedRegion` fast-paths small ranges by inspecting shadow words. `ACCESS_MEMORY_RANGE` checks size overflow, performs a full poisoned-region query if needed, evaluates interceptor and stack suppressions, and reports a generic error. `CHECK_RANGES_OVERLAP` reports string/memory overlap errors with suppression support.

## Dependencies
It includes ASan internal/interface/mapping headers and interception declarations. Reporting functions, stack capture macros, and suppression helpers are provided by implementation includes.

## Integration Points
String interceptors, memintrinsic interceptors, syscall checks, and common sanitizer interceptors use these macros to avoid adding extra stack frames.

## Risks
Macro-based implementation is sensitive to argument side effects and stack macro availability. Fast-path assumptions rely on minimum redzone size and shadow granularity.

## Test/Build Signals
Range-check tests should exercise overflow, poisoned first/last byte, suppressed interceptors, stack suppressions, and overlapping ranges.
