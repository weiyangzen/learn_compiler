# Research: sources/llvm-project/compiler-rt/lib/profile/CMakeLists.txt

## Purpose
This CMake file defines the compiler-rt `profile` component and builds the `clang_rt.profile` static runtime. It detects target capabilities, assembles profile runtime sources/headers, applies platform flags, and wires runtime targets for Apple and non-Apple builds.

## Important APIs/Data Structures
Important CMake variables include `PROFILE_SOURCES`, `PROFILE_HEADERS`, `EXTRA_FLAGS`, `PROFILE_LINK_LIBS`, `COMPILER_RT_TARGET_HAS_ATOMICS`, `COMPILER_RT_TARGET_HAS_FCNTL_LCK`, `COMPILER_RT_TARGET_HAS_FLOCK`, `COMPILER_RT_TARGET_HAS_UNAME`, `COMPILER_RT_PROFILE_BAREMETAL`, and `COMPILER_RT_GPU_BUILD`. It calls `add_compiler_rt_component`, `add_compiler_rt_runtime`, `CHECK_CXX_SOURCE_COMPILES`, and `append_list_if`.

## Control Flow
The script first probes atomic operations, file locking, `flock`, and `uname`. It defines core profile sources, conditionally appends filesystem/value/gcov sources when not baremetal, adds Windows mmap support when needed, then sets include directories and flags. GPU builds receive freestanding/no-gpulib/LTO-related flags. Finally it creates `clang_rt.profile` with OS selection on Apple and architecture selection elsewhere.

## Dependencies
This file depends on compiler-rt CMake infrastructure and source files in `lib/profile`. It also refers to generated or adjacent files not in this work item, including `InstrProfilingVersionVar.c`, `InstrProfilingWriter.c`, `InstrProfilingValue.c`, and `WindowsMMap.c`.

## Integration Points
The configuration determines which runtime features are compiled into the profile library for a target: filesystem output, GCDA support, value profiling, platform section discovery, GPU support, and baremetal exclusions.

## Risks
Feature probes feed preprocessor macros used throughout the runtime. Incorrect detection can silently disable locking, atomics, or hostname support. Baremetal and GPU source filtering is especially sensitive because some profile files intentionally avoid libc.

## Test/Build Signals
Successful CMake configuration should report valid feature probes and produce `clang_rt.profile`. Build failures often point to an unsupported source being included for a target or a missing capability macro.
