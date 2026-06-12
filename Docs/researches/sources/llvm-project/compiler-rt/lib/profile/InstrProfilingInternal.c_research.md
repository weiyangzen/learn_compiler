# Research: sources/llvm-project/compiler-rt/lib/profile/InstrProfilingInternal.c

## Purpose
This file stores and exposes the process-local raw-profile dumped flag for non-Fuchsia builds. It is a tiny state holder used by file-writing code to prevent duplicate dumps.

## Important APIs/Data Structures
The key static variable is `ProfileDumped`. Public internal APIs are `lprofProfileDumped` and `lprofSetProfileDumped`.

## Control Flow
`lprofProfileDumped` returns the current flag. `lprofSetProfileDumped` assigns a new flag value. The file is omitted on Fuchsia, which provides its own behavior in the platform file.

## Dependencies
The file includes `InstrProfilingInternal.h` and is guarded out for `__Fuchsia__`.

## Integration Points
`InstrProfilingFile.c` checks this flag before writing, `InstrProfiling.c` sets or clears it during dump/reset operations, and Fuchsia overrides the behavior because profile data is published differently.

## Risks
The flag is a simple static `unsigned` with no synchronization. Concurrent explicit dumps may race unless higher-level code serializes them.

## Test/Build Signals
Expected behavior is that repeated `__llvm_profile_dump` or atexit write attempts avoid duplicate output once the flag is set, and `__llvm_profile_reset_counters` clears it for another dump.
