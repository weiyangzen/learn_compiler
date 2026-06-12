# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/MIF/MIFOps.h

## Purpose
This header exposes generated C++ classes for MIF operations. It includes the FIR type API, the MIF dialect declaration, LLVM dialect support, and MLIR operation definitions, then imports generated operation declarations.

## Important APIs/Data Structures
- `#define GET_OP_CLASSES` selects generated operation class declarations from `flang/Optimizer/Dialect/MIF/MIFOps.h.inc`.
- The generated classes correspond to the operations declared in `MIFOps.td`, such as image queries, synchronization, collectives, teams, and coarray allocation/deallocation.

## Control Flow
There is no direct runtime control flow in the header. It is an include wrapper around generated operation declarations.

## Dependencies
It includes `FIRType.h`, `MIFDialect.h`, `mlir/Dialect/LLVMIR/LLVMDialect.h`, and `mlir/IR/OpDefinition.h`. It depends on TableGen output from `MIFOps.td` and on MIF dialect generated declarations.

## Integration Points
C++ code building, verifying, parsing, printing, lowering, or transforming MIF operations includes this header. The inclusion of FIR types reflects that MIF operation operands/results are largely FIR descriptors, references, and boxes.

## Risks
The generated include must exist before compilation. Operation users are sensitive to TableGen changes in `MIFOps.td`; changes to operand names, builders, or verifier flags alter generated APIs exposed here.

## Test/Build Signals
Build signals include successful generation and compilation of `MIFOps.h.inc`. Behavioral tests should parse/print MIF operations, instantiate generated builders, and compile any verifier/lowering implementation that uses these op classes.
