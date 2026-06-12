# Research: sources/llvm-project/libclc/clc/lib/amdgpu/CMakeLists.txt

## Purpose
This file is the AMDGPU implementation CMake manifest for libclc. It enumerates OpenCL C compilation units and attaches target-specific source options for the subset of builtins listed in the manifest.

## Important APIs/Data Structures
- The main symbol vocabulary is `_CLC_TARGET`, `clc_add_sources`, `clc_qualifier`, `clc_cbrt`, `clc_exp`, `clc_exp2`, `clc_exp2_fast`, `clc_exp10`, `clc_fmod`, `clc_frexp`.
- The manifest references source entries such as `address_space/clc_qualifier.cl`, `math/clc_cbrt.cl`, `math/clc_exp.cl`, `math/clc_exp2.cl`, `math/clc_exp2_fast.cl`, `math/clc_exp10.cl`, `math/clc_fmod.cl`, `math/clc_frexp.cl`, `math/clc_half_exp.cl`, `math/clc_half_exp2.cl`, `math/clc_half_exp10.cl`, `math/clc_half_log.cl`.

## Control Flow
- CMake control flow is declarative: `libclc_add_sources` gathers files and `libclc_set_source_options` applies flags to selected entries.

## Dependencies
- It depends on AMDGPU target support, backend builtin availability, and the generic libclc ABI for matching public declarations.
- It depends on libclc CMake helper functions such as `libclc_add_sources` and `libclc_set_source_options`.

## Integration Points
- Build integration occurs when the parent libclc build includes this manifest for the selected target, turning listed `.cl` files into bitcode library objects.
- The fragment plugs into the AMDGPU source list and must preserve the same ABI as generic declarations while using target-specific operations.

## Risks
- Build-list drift is the main risk: declarations can exist without compiled implementations, or target-specific replacements can shadow generic files incorrectly.

## Test/Build Signals
- A useful build signal is successful CMake configuration plus libclc bitcode generation for the target named by `LIBCLC_CLC_TARGET`.
- AMDGPU-specific build and codegen tests are important because these fragments may depend on backend intrinsics or attributes.
