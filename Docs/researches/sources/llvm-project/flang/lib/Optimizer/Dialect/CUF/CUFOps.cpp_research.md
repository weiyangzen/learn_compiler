# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/CUF/CUFOps.cpp

## Purpose
This file implements hand-written builders, verifiers, parsers, printers, and movement-interface hooks for CUDA Fortran operations generated from CUF TableGen definitions.

## Important APIs/Data Structures
Important functions include `wrapAllocaResultType`, `AllocOp::build`, `checkCudaAttr`, `checkStreamType`, verifiers for allocation, transfer, deallocation, kernel launch, kernel, register kernel, and stream cast operations. It also defines parser/printer helpers for CUF kernel launch values and loop control.

## Control Flow
Allocation and free verifiers restrict allowed CUDA data attributes. Allocation/deallocation verifiers validate descriptor and errmsg/stat combinations. Data transfer verification accepts reference/descriptor combinations or constant trivial sources. Kernel parser/printer routines handle `*`, scalar, or parenthesized value forms and loop bounds. `RegisterKernelOp::verify` resolves symbols in the enclosing module and GPU module or binary.

## Dependencies
The file depends on CUF ops/attributes/dialect headers, FIR attributes/types, GPU and LLVM dialects, MLIR attributes, diagnostics, matchers, pattern match support, and generated CUF op classes.

## Integration Points
CUF operation verification protects later lowering and runtime registration. `KernelOp` implements loop-region access and movement constraints used by LICM-like passes. `RegisterKernelOp` integrates CUF host-side registration with GPU module or binary symbols.

## Risks
Verifier messages reveal important invariants: stream operands must be references to i64, `errmsg` requires `stat`, and kernel reduction operands must match reduction attributes. `KernelOp::canMoveOutOf` blocks moving reference and symbol users out of kernels to preserve implicit data mapping; loosening it can break offload semantics.

## Test/Build Signals
Tests should cover valid and invalid CUF allocation/free attributes, stream typing, data transfer forms, kernel loop parse/print, reduction verification, register-kernel symbol lookup, shared memory builders, and operation movement behavior.
