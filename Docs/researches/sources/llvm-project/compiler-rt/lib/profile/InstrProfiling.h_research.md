# Research: sources/llvm-project/compiler-rt/lib/profile/InstrProfiling.h

## Purpose
This public header declares compiler-rt's instrumentation profiling runtime interface. It defines raw-profile data structures from generated metadata and exposes APIs for buffer writing, file writing, merging, section discovery, counter management, value profiling, GPU instrumentation, and GCOV initialization.

## Important APIs/Data Structures
Key structures are `__llvm_profile_data`, `__llvm_profile_header`, `ValueProfNode`, `VTableProfData`, `__llvm_profile_gpu_sections`, and `__llvm_gcov_init_func_struct`. Important APIs include `__llvm_profile_write_buffer`, `__llvm_profile_write_file`, `__llvm_profile_merge_from_buffer`, `__llvm_profile_check_compatibility`, `__llvm_profile_set_filename`, `__llvm_profile_set_file_object`, `__llvm_profile_dump`, section-boundary accessors, size helpers, and profile version/magic helpers.

## Control Flow
The header itself has no runtime control flow, but its declarations encode the lifecycle: initialize file/runtime, collect counters in instrumented sections, optionally merge existing data, write to buffer/file, and mark/reset dump state.

## Dependencies
It includes `InstrProfilingPort.h`, `<stddef.h>`, optionally `<stdio.h>`, `profile/instr_prof_interface.h`, and generated `profile/InstrProfData.inc`. It defines `__LLVM_INSTR_PROFILE_GENERATE` around the interface include so runtime APIs are declared correctly.

## Integration Points
Compiler-generated instrumentation calls and runtime source files share this header as their ABI contract. Platform files implement the section-boundary functions declared here, and file/buffer/merge utilities implement the writing and merging functions.

## Risks
Struct layouts are generated from `InstrProfData.inc` and must remain synchronized with compiler instrumentation and profile readers. Public APIs involving `FILE *` are excluded in baremetal builds, so callers must respect configuration.

## Test/Build Signals
A strong build signal is successful compilation across C and C++ runtime files with matching generated profile definitions. Runtime compatibility checks depend on this header's layout matching the compiler-emitted data.
