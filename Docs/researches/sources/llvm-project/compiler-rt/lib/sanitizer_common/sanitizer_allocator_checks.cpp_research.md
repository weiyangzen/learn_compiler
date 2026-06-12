# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_checks.cpp

## Purpose
Provides the out-of-line errno-setting helper for sanitizer allocator failure checks.

## Important APIs/Data Structures
Implements `__sanitizer::SetErrnoToENOMEM()` by assigning `errno = errno_ENOMEM`.

## Control Flow
The function simply sets sanitizer_common's errno abstraction to ENOMEM; there is no branching.

## Dependencies
Depends on `sanitizer_errno.h` for `errno` and `errno_ENOMEM`. It intentionally avoids putting that include into the header to reduce conflicts with system errno headers.

## Integration Points
`sanitizer_allocator_checks.h` calls this from `SetErrnoOnNull`, which allocator APIs can use when returning null to user-facing allocation calls.

## Risks
Correctness depends on sanitizer errno abstraction matching the platform's errno model. Keeping this out-of-line avoids header conflicts but adds a link dependency for users of `SetErrnoOnNull`.

## Test/Build Signals
Allocator API tests that expect ENOMEM after null allocation validate this file. Builds of `RTSanitizerCommonLibc` include this source via sanitizer_common CMake.

