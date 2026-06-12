# Research: sources/llvm-project/flang/include/flang/Optimizer/HLFIR/Passes.h

## Purpose
`Passes.h` declares the public HLFIR pass entry points generated from `Passes.td`. It is the include used by pipeline construction and tools that register or instantiate HLFIR passes.

## Important APIs/data structures
The header includes FP max/min behavior support, MLIR func ops, MLIR pass APIs, and generated declarations via `flang/Optimizer/HLFIR/Passes.h.inc`. `GEN_PASS_DECL` and `GEN_PASS_REGISTRATION` request generated pass constructors, option structures, and registration functions in namespace `hlfir`.

## Control flow
There is no runtime algorithm in the header. Compile-time macro expansion generates the pass declaration and registration surface.

## Dependencies
It depends on MLIR pass infrastructure and the generated `Passes.h.inc` artifact from the HLFIR CMake TableGen target.

## Integration points
FIR/HLFIR pass pipelines include this header to add HLFIR passes such as bufferization, intrinsic lowering, expression simplification, and conversion to FIR.

## Risks
The header is sensitive to generated include availability and namespace consistency. New pass options in TableGen may require additional C++ includes if their types are not already visible.

## Test/build signals
Build success confirms the generated declarations are available. Runtime pass registration can be checked through pass pipeline parsing and tool help output for HLFIR pass names.
