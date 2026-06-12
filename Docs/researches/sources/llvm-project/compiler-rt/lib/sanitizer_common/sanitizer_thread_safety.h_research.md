# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_thread_safety.h

## Purpose
Defines portability macros for Clang thread-safety annotations used throughout sanitizer common code.

## Important APIs and Data Structures
Macros include `SANITIZER_MUTEX`, `SANITIZER_SCOPED_LOCK`, `SANITIZER_GUARDED_BY`, `SANITIZER_PT_GUARDED_BY`, `SANITIZER_REQUIRES`, `SANITIZER_REQUIRES_SHARED`, `SANITIZER_ACQUIRE`, `SANITIZER_ACQUIRE_SHARED`, `SANITIZER_TRY_ACQUIRE`, `SANITIZER_RELEASE`, `SANITIZER_RELEASE_SHARED`, `SANITIZER_EXCLUDES`, `SANITIZER_CHECK_LOCKED`, and `SANITIZER_NO_THREAD_SAFETY_ANALYSIS`.

## Control Flow
There is no runtime control flow. Under Clang, macros expand to `__attribute__((...))`; under other compilers, they expand to nothing, preserving portability.

## Dependencies
The file depends only on compiler preprocessor support and `__clang__` detection. It intentionally avoids including other sanitizer headers.

## Integration Points
Sanitizer mutex classes, scoped locks, registries, and data structures use these macros to communicate lock contracts to Clang's static thread-safety analysis while staying buildable with GCC or other compilers.

## Risks
Non-Clang builds receive no static checking, so annotation mistakes may only be caught on Clang configurations. Macro names must remain aligned with Clang's accepted attribute spelling. Over-annotation can create false positives that developers may suppress with `SANITIZER_NO_THREAD_SAFETY_ANALYSIS`.

## Test and Build Signals
Build signals include Clang builds with thread-safety analysis enabled and non-Clang builds confirming empty macro portability. There is no runtime behavior to test directly; value comes from diagnostics in annotated code.
