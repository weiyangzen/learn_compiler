# Research: sources/llvm-project/compiler-rt/include/profile/instr_prof_interface.h

## Purpose
This public C interface lets instrumented programs control LLVM source-based/profile-guided instrumentation output at runtime. It supports overriding the profile filename, resetting counters, and manually dumping profile data.

## Important APIs/Data Structures
The exported APIs are `__llvm_profile_set_filename(const char *Name)`, `__llvm_profile_reset_counters(void)`, and `__llvm_profile_dump(void)`. When `COMPILER_RT_INSTR_PROFILING` is not defined, the header provides no-op macro definitions so code can compile without the profiling runtime.

## Control Flow
With instrumentation profiling enabled, declarations are exposed in `extern "C"` for C++ compatibility. Without it, calls are replaced by no-op macros or a successful zero return for dump.

## Dependencies
The header depends only on C/C++ linkage guards and the `COMPILER_RT_INSTR_PROFILING` preprocessor symbol. Implementations live in the profile runtime library.

## Integration Points
Applications and tests include this header to control profile runtime behavior. `include/CMakeLists.txt` installs it when `COMPILER_RT_BUILD_PROFILE` is enabled.

## Risks
The fallback macros can hide missing runtime linkage by compiling calls away when the profiling macro is absent. Manual dump/reset interactions must match runtime expectations for continuous mode and file naming.

## Test/Build Signals
Signals include successful compilation with and without `COMPILER_RT_INSTR_PROFILING`, link-time resolution of `__llvm_profile_*` functions when enabled, and profile runtime tests that confirm files are written/reset as expected.
