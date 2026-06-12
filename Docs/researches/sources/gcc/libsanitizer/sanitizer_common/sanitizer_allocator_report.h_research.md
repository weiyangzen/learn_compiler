# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_report.h

## Purpose
Declares the shared allocator fatal-reporting API used by sanitizer runtimes. It provides a narrow interface that allocator code can call without depending on the reporting implementation details in the `.cpp`.

## Important APIs/Data Structures
- Function declarations for all fatal allocator reports:
  `ReportCallocOverflow`
  `ReportReallocArrayOverflow`
  `ReportPvallocOverflow`
  `ReportInvalidAllocationAlignment`
  `ReportInvalidAlignedAllocAlignment`
  `ReportInvalidPosixMemalignAlignment`
  `ReportAllocationSizeTooBig`
  `ReportOutOfMemory`
  `ReportRssLimitExceeded`
- All functions are marked `NORETURN`, which is a contract both for optimizer behavior and for callers that should not continue execution afterward.
- Uses `StackTrace` pointers to attach origin information to allocator failures.

## Control Flow
This header has no executable control flow. Its role is to expose fatal report entry points so allocator components can branch into the shared reporting path instead of inlining bespoke diagnostics.

## Dependencies
- `sanitizer_internal_defs.h` for `NORETURN` and fundamental sanitizer types.
- `sanitizer_stacktrace.h` for the `StackTrace` type used in all declarations.

## Integration Points
Included by allocator code inside libsanitizer. The declarations are the stable call boundary between allocation logic and shared reporting logic, which helps keep message formatting and error summaries uniform across tools.

## Risks
- Callers must honor the `StackTrace` lifetime and pass meaningful context; otherwise reports degrade in usefulness.
- The header does not encode preconditions beyond types, so misuse such as null `StackTrace` pointers would surface only at runtime in the implementation.

## Test/Build Signals
The main build signal is that all allocator translation units compile and link against the implementation in `sanitizer_allocator_report.cpp`. Runtime tests that assert fatal allocator diagnostics indirectly cover this header contract.
