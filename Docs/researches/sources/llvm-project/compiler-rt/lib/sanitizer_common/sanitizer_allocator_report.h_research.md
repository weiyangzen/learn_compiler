# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_report.h

## Purpose

This header declares shared allocator error-reporting entry points for sanitizer runtimes. It gives allocator and interceptor code a common fatal-report API without exposing implementation details.

## Important APIs/Data Structures

The API consists of `NORETURN` functions for allocation overflow, invalid alignment variants, allocation-size-too-big, out-of-memory, and RSS-limit-exceeded reporting. All report functions accept enough context to describe the failure and, except the RSS limit case, a `const StackTrace *` for user stack reporting.

## Control Flow

There is no executable flow in this header. The declared functions are implemented in `sanitizer_allocator_report.cpp`; callers validate allocation parameters and branch to these fatal helpers on error.

## Dependencies

It includes `sanitizer_internal_defs.h` for `uptr` and `NORETURN`, and `sanitizer_stacktrace.h` for `StackTrace`.

## Integration Points

The header integrates allocator checks, malloc-family interceptors, and tool-specific allocator frontends with common sanitizer reporting. It also supports consistent report summaries for tools such as ASan, MSan, and TSan that share sanitizer_common.

## Risks

Because these functions are fatal and user-visible, callers must only invoke them after deciding the sanitizer policy is to terminate. The declarations must remain synchronized with the implementation and with tests that match report categories.

## Test/Build Signals

Build signals are any compiler-rt sanitizer runtime build including allocator reporting. Runtime signals are allocator negative tests that check report categories like `calloc-overflow`, `invalid-allocation-alignment`, and `out-of-memory`.
