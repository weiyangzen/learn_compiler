# Research: sources/llvm-project/libc/src/__support/time/linux/CMakeLists.txt

## Purpose
Registers Linux internal clock get/set object targets.

## Important APIs/Data Structures
Targets are `clock_gettime` and `clock_settime`.

## Control Flow
The file adds two object libraries, each with the shared public-ish support header and its Linux source file.

## Dependencies
`clock_gettime` depends on syscall headers, clock/timespec types, common/error support, OSUtil, and Linux vDSO support. `clock_settime` depends on syscall headers, clock/timespec types, common/error support, and OSUtil.

## Integration Points
Consumed by parent time CMake as platform implementations for internal clock APIs.

## Risks
Linux syscall availability varies by architecture; source files handle `clock_gettime64`/`clock_settime64` but CMake must still provide correct headers.

## Test/Build Signals
Builds on time32 and time64 Linux ABIs are important. Runtime tests should cover vDSO and syscall fallback where possible.
