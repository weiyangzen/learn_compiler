# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/Inputs/static-accessed-through-instance/__clang_cuda_builtin_vars.h
## Purpose
This source is a clang-tidy test asset for `readability-static-accessed-through-instance`. It provides CUDA builtin variable stubs for tests that need static CUDA-like members accessed through implicit instances. The file has 36 source lines, 0 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `readability-static-accessed-through-instance`
- Key classes/structs: `struct __cuda_builtin_threadIdx_t {`, `struct __cuda_builtin_blockIdx_t {`, `struct __cuda_builtin_blockDim_t {`, `struct __cuda_builtin_gridDim_t {`
- Preprocessor entries: `#define ___CLANG_CUDA_BUILTIN_VARS_H_`, `#define __CUDA_DEVICE_BUILTIN(FIELD) \`
Representative declarations and stubs used by the matcher include:
- `#define ___CLANG_CUDA_BUILTIN_VARS_H_`
- `#define __CUDA_DEVICE_BUILTIN(FIELD) \`
- `static unsigned int FIELD;`

## Control Flow
The file is a fixture, so control flow is limited to preprocessing and declaration parsing when included by a clang-tidy lit test.

## Dependencies
- This file depends on the driver test that places its directory on an include path or system include path.
- Semantically depends on readability-check matcher configuration and fixture include behavior.

## Integration Points
This file integrates as a test fixture under `clang-tools-extra/test/clang-tidy/checkers`. It is reached through include search paths configured by nearby driver tests, so its path and basename are part of the tested behavior.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. Because this is an input file, adding realistic library content can accidentally change which includes or declarations the driver observes.

## Test/Build Signals
- Standalone lit test: no; it is validated indirectly when included by its driver test.
- Language mode is C++ or header parsing under the driver command.
