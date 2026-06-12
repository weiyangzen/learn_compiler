# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/LowerRepackArrays.cpp

## Purpose
This file implements the `LowerRepackArraysPass`, which expands `fir.pack_array` and `fir.unpack_array` into ordinary FIR control flow, descriptor operations, temporary allocation, shallow-copy runtime calls, and deallocation. It prepares repacking operations for later codegen while still relying on structured FIR control flow such as `fir.if`.

## Important APIs/Data Structures
Key rewrite patterns are `PackArrayConversion` and `UnpackArrayConversion`. `PackArrayConversion::allocateTempBuffer` builds a temporary array box with lower bounds, extents, type parameters, optional dynamic type mold, and stack or heap allocation. `genRepackedBox` decides whether a temporary is needed and emits the box-producing `fir.if`. Helper functions include `canAllocateTempOnStack` and the templated `repackIsSafe`.

## Control Flow
`PackArrayConversion::matchAndRewrite` first checks safety attributes, presence of the original box, and unsupported constraints. Present boxes go through `genRepackedBox`; absent boxes return unchanged. `genRepackedBox` computes dynamic character length parameters if needed, tests for non-contiguity and non-emptiness, and only then allocates and optionally shallow-copies into a temporary. `UnpackArrayConversion` checks presence, compares temporary and original addresses, optionally copies back, and frees heap memory when required.

## Dependencies
The pass depends on FIR builder utilities, character helpers, mutable box/runtime helpers, transformational runtime shallow copy, FIR dialect operations, OpenACC/OpenMP transformational attribute dialect registration, MLIR greedy rewrite infrastructure, and generated pass declarations from `CGPasses.h.inc`.

## Integration Points
The pass is registered through `GEN_PASS_DEF_LOWERREPACKARRAYSPASS`. It should run before structured FIR control flow is lowered and after producers emit `fir.pack_array`/`fir.unpack_array`. Runtime integration is through `fir::runtime::genShallowCopy` and heap cleanup through `fir::FreeMemOp`.

## Risks
Several cases are explicit TODOs: pack constraints, heuristics, dynamically safe attributes, and parameterized derived type temporaries. Stack allocation is conservative for polymorphic types, so allocation/deallocation decisions must stay synchronized between pack and unpack. Incorrect lower bounds, extents, or dynamic type handling would corrupt descriptors.

## Test/Build Signals
Build coverage is signaled by the codegen pass generated include and successful compilation against FIR builder/runtime APIs. Behavioral tests should cover absent optional arrays, contiguous no-op paths, non-contiguous copy-in/copy-out, `no_copy`, stack-vs-heap deallocation, character dynamic length, and unsafe repack attributes.
