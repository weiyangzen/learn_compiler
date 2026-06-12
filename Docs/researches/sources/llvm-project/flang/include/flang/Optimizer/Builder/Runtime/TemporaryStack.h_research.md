# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/TemporaryStack.h

## Purpose
`Runtime/TemporaryStack.h` declares runtime-call builders for opaque stacks used to hold temporary values or descriptors. These stacks support lowering patterns that need indexed storage of runtime-produced temporaries.

## Important APIs/Data Structures
Value-stack APIs are `genCreateValueStack`, `genPushValue`, `genValueAt`, and `genDestroyValueStack`. Descriptor-stack APIs are `genCreateDescriptorStack`, `genPushDescriptor`, `genDescriptorAt`, and `genDestroyDescriptorStack`. The stack handle is an opaque pointer MLIR value.

## Control Flow
Lowering creates a stack, pushes boxed values or descriptors as they are produced, retrieves entries by index into a return value box, and destroys the stack during cleanup. Value and descriptor stacks are separate runtime abstractions.

## Dependencies
The header forward declares MLIR value/location and `fir::FirOpBuilder`. Exact stack representation is hidden in the runtime.

## Integration Points
This API can support transformational intrinsics, constructors, or temporary management patterns requiring variable-length intermediate storage. It integrates with descriptor boxing and cleanup generation.

## Risks
Stack handles are opaque and must be destroyed exactly once. Indexing must match push order, and return boxes must have compatible descriptor/value shape. Missing cleanup risks leaks.

## Test/Build Signals
Tests should verify create/push/access/destroy call sequences in lowering paths that use temporary stacks. Runtime tests should cover multiple entries, descriptor retrieval, and cleanup on exceptional or early-exit paths.
