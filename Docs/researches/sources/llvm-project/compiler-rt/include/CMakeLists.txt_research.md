# Research: sources/llvm-project/compiler-rt/include/CMakeLists.txt

## Purpose
This CMake file selects which public compiler-rt headers should be copied to the build tree and installed. Header groups are conditional on enabled runtime families such as sanitizers, MemProf, XRay, ORC, and profile.

## Important APIs/Data Structures
It defines header lists `SANITIZER_HEADERS`, `FUZZER_HEADERS`, `MEMPROF_HEADERS`, `XRAY_HEADERS`, `ORC_HEADERS`, `PROFILE_HEADERS`, and the aggregate `COMPILER_RT_HEADERS`. It creates the `compiler-rt-headers` custom target and optional `install-compiler-rt-headers` and stripped install targets for non-IDE generators.

## Control Flow
The file conditionally populates header lists from `COMPILER_RT_BUILD_*` options, sets `output_dir` under `${COMPILER_RT_OUTPUT_DIR}/include`, and loops over every selected header to create a `copy_if_different` custom command. It then installs each header group to the matching include subdirectory.

## Dependencies
It depends on build options initialized by compiler-rt configuration, the top-level `compiler-rt` target, `COMPILER_RT_OUTPUT_DIR`, `COMPILER_RT_INSTALL_INCLUDE_DIR`, and CMake install component handling.

## Integration Points
Runtime builds depend on `compiler-rt-headers` so test compiles and consumers can include generated build-tree headers. Install packaging consumes the `compiler-rt-headers` component.

## Risks
Header availability is tied to runtime build toggles, so enabling MemProf without sanitizers has special duplicated installs for allocator and common sanitizer headers. Adding a new public header requires updating the correct group and install destination.

## Test/Build Signals
Build output includes `Copying compiler-rt's <header>...` messages and the `compiler-rt-headers` target. Install signals are files placed under include subdirectories such as `sanitizer`, `fuzzer`, `orc`, and `profile`.
