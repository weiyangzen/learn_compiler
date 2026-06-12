# Research: sources/llvm-project/libclc/clc/lib/generic/CMakeLists.txt

## Purpose
This file is the generic implementation CMake manifest for libclc. It enumerates OpenCL C compilation units and attaches target-specific source options for the subset of builtins listed in the manifest.

## Important APIs/Data Structures
- The main symbol vocabulary is `_CLC_TARGET`, `clc_add_sources`, `clc_prefetch`, `clc_atomic_compare_exchange`, `clc_atomic_dec`, `clc_atomic_exchange`, `clc_atomic_fetch_add`, `clc_atomic_fetch_and`, `clc_atomic_fetch_max`, `clc_atomic_fetch_min`.
- The manifest references source entries such as `async/clc_prefetch.cl`, `atomic/clc_atomic_compare_exchange.cl`, `atomic/clc_atomic_dec.cl`, `atomic/clc_atomic_exchange.cl`, `atomic/clc_atomic_fetch_add.cl`, `atomic/clc_atomic_fetch_and.cl`, `atomic/clc_atomic_fetch_max.cl`, `atomic/clc_atomic_fetch_min.cl`, `atomic/clc_atomic_fetch_or.cl`, `atomic/clc_atomic_fetch_sub.cl`, `atomic/clc_atomic_fetch_xor.cl`, `atomic/clc_atomic_flag_clear.cl`.

## Control Flow
- CMake control flow is declarative: `libclc_add_sources` gathers files and `libclc_set_source_options` applies flags to selected entries.

## Dependencies
- It depends on generic libclc helper builtins and OpenCL scalar/vector types selected by the including `.cl` file.
- It depends on libclc CMake helper functions such as `libclc_add_sources` and `libclc_set_source_options`.

## Integration Points
- Build integration occurs when the parent libclc build includes this manifest for the selected target, turning listed `.cl` files into bitcode library objects.
- The fragment is integrated by a corresponding `.cl` wrapper and must match the declaration emitted by include headers.

## Risks
- Build-list drift is the main risk: declarations can exist without compiled implementations, or target-specific replacements can shadow generic files incorrectly.

## Test/Build Signals
- A useful build signal is successful CMake configuration plus libclc bitcode generation for the target named by `LIBCLC_CLC_TARGET`.
