# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_thread_safety.h

## Purpose
This header defines portability macros for Clang thread-safety annotations so sanitizer code can express locking contracts without hard-depending on Clang in all builds.

## Important APIs/Data Structures
- `SANITIZER_THREAD_ANNOTATION(x)`: base wrapper around `__attribute__((x))` on Clang.
- Capability and locking macros:
  - `SANITIZER_MUTEX`
  - `SANITIZER_SCOPED_LOCK`
  - `SANITIZER_GUARDED_BY`
  - `SANITIZER_PT_GUARDED_BY`
  - `SANITIZER_REQUIRES`, `SANITIZER_ACQUIRE`, `SANITIZER_RELEASE`
  - `SANITIZER_CHECK_LOCKED`
  - `SANITIZER_NO_THREAD_SAFETY_ANALYSIS`

## Control Flow
- When compiling with Clang, each macro expands to the corresponding thread-safety attribute.
- On non-Clang compilers, all macros become empty so the same source remains portable without annotation support.

## Dependencies
- Depends only on the compiler preprocessor environment, specifically `__clang__`.

## Integration Points
- Used by classes like `ThreadRegistry` and `ThreadArgRetval` to annotate mutex capabilities and lock requirements.
- Helps sanitizer code communicate invariants to Clang’s thread-safety analysis without introducing runtime cost.

## Risks
- Non-Clang builds lose all static-analysis coverage silently, so annotation mistakes may go unnoticed there.
- Because these are macro wrappers, misuse can compile cleanly but still express the wrong locking contract to the analyzer.

## Test/Build Signals
- The main signal is compiler behavior: Clang should accept and analyze the annotations, while other compilers should compile the same code with the macros elided.
- The header is foundational but intentionally simple, which reduces runtime risk and shifts validation toward build-time analysis.
