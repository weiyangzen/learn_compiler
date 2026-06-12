# Research: sources/llvm-project/flang/lib/Semantics/check-cuda.cpp

## Purpose

Implements CUDA, CUF kernel, and related device-context semantic checks. It canonicalizes CUF kernel directives with following `DO` constructs, rejects unsupported statements or calls in device code, validates CUF kernel loop nesting and reductions, checks host arrays in device contexts, tracks OpenACC/offload device construct depth, and diagnoses unsupported CUDA data movement through assignment and I/O.

## Important APIs/data structures

- `CanonicalizeCUDA(parser::Program &)` runs a parser `Mutator` that merges adjacent `CUFKernelDoConstruct` and `DoConstruct` nodes when needed.
- `DeviceExprChecker` traverses evaluate expressions and rejects procedure calls not allowed in device code, with an exception for CUDA device/host-device procedures, `ieee_arithmetic`, and specific intrinsics.
- `FindHostArray` traverses expressions/symbols to find host arrays referenced from device code.
- `ActionStmtChecker<CUF_KERNEL>` recursively validates action-statement parse-tree shapes and special-cases assignments, calls, allocation/deallocation, `IF`, nullify, and pointer assignment.
- `DeviceContextChecker<IsCUFKernelDo>` recursively walks execution blocks, statements, constructs, loops, cases, and if constructs to enforce device-code restrictions.
- `DoConstructTightNesting` computes tightly nested counted `DO` depth or `DO CONCURRENT` index count for CUF kernels.
- `CheckReduce` validates CUF reduction operator compatibility with reduction variable types.
- `CUDAChecker` maintains `deviceConstructDepth_` across CUF, OpenACC, and offloaded `DO CONCURRENT` constructs.

## Control flow

`CanonicalizeCUDA` walks the full parser program and, within each block, attaches a following `DoConstruct` to a `CUFKernelDoConstruct` that lacks an embedded loop. Device subprogram `Enter` hooks characterize the subprogram symbol and, for non-host CUDA subprograms, run `DeviceContextChecker` over the execution part.

For CUF kernel constructs, `Enter` evaluates the optional depth expression, validates positive depth, checks that the following loop nest is deep enough and tightly nested, runs device-context checks over the innermost body, validates reductions, and increments device depth. Corresponding `Leave` decrements depth. OpenACC compute, combined, loop, and enabled offload `DO CONCURRENT` hooks also adjust depth.

Host-side assignment checking skips device contexts, then inspects typed assignments for device symbols. It rejects host assignments whose right side has multiple nonmanaged device objects and rejects unsupported implicit transfers into CUDA device data. Print checking in host code rejects output expressions containing device, constant, or use-device CUDA data.

## Dependencies

The file depends on parser parse-tree traversal/mutation, evaluate folding and traversal tools, semantic expression/symbol/tools helpers, CUDA attribute enums from common semantic data, and LLVM `StringSet`. Important external helpers include `IsCUDADeviceContext`, `FindCUDADeviceContext`, `HasOpenACCRoutineDirective`, `CollectCudaSymbols`, `evaluate::GetNbOfCUDADeviceSymbols`, `evaluate::HasCUDAImplicitTransfer`, and `semantics::GetAssignment`.

## Integration points

CUDA checking is coupled to parser canonicalization, expression analysis, symbol CUDA attributes, language feature flags, OpenACC semantic constructs, and assignment semantics. It relies on typed calls and assignments already being present, so it is not a parser-only pass. Its diagnostics protect lowering from unsupported device-side operations and ambiguous host/device memory transfers.

## Risks

Device legality is encoded by parse-tree recursion and expression traversal; new executable constructs or action statements must be added or they may be rejected too broadly or accepted accidentally. `deviceConstructDepth_` correctness depends on balanced traversal. CUF loop-depth validation assumes canonicalized loop structure and can misdiagnose if parser normalization changes. Host-array detection includes CUDA attribute exceptions and device dummy-context exceptions, so attribute compatibility changes require careful retesting.

## Test/build signals

Tests should cover canonicalizing standalone CUF directives, missing or insufficient loop nests, invalid CUF reduction operator/type combinations, disabled warp match functions, illegal device calls, host arrays referenced from device code, unsupported statements in device and CUF kernel code, OpenACC compute depth, host CUDA transfer assignments, and device data in `PRINT`. Build signals require parser CUDA/OpenACC nodes and evaluate traversal templates to compile.
