# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CUF/CUFOps.td

## Purpose

`CUFOps.td` defines CUDA Fortran MLIR operations for device allocation, deallocation, data transfers, kernel launch/directive regions, CUDA module registration, device address lookup, shared memory, and stream casting.

## Important APIs and Data Structures

Important ops include `cuf.alloc`, `cuf.free`, `cuf.allocate`, `cuf.deallocate`, `cuf.sync_descriptor`, `cuf.data_transfer`, `cuf.kernel_launch`, `cuf.kernel`, `cuf.register_module`, `cuf.register_kernel`, `cuf.device_address`, `cuf.shared_memory`, and `cuf.stream_cast`. Traits and interfaces include memory effects, `AttrSizedOperandSegments`, `CallOpInterface`, `CUDAKernelOpInterface`, `LoopLikeOpInterface`, `OperationMoveOpInterface`, `Pure`, and `NoMemoryEffect`.

## Control Flow

TableGen emits operation classes, builders, parsers/printers, and verifier hooks. The operations model host-device runtime actions and kernel-region control flow; `cuf.kernel` owns a region and loop-control operands, while `cuf.kernel_launch` models a callable launch with grid/block dimensions.

## Dependencies

The file includes CUF dialect and attributes, FIR attributes/types/interfaces, CUDA kernel and move interfaces, MLIR GPU and LLVM op bases, loop-like interfaces, and builtin attributes.

## Integration Points

CUF lowering creates these operations from CUDA Fortran constructs. Later transformations lower allocation, transfer, registration, and stream abstractions toward runtime calls, GPU dialect constructs, or LLVM IR translation.

## Risks

Operand segment indices and extra class helpers must stay aligned with argument ordering. Memory effects drive optimization legality. Kernel boundary and move interfaces must prevent invalid motion across device execution regions. Verifiers are essential because many ops encode runtime ABI contracts.

## Test/Build Signals

Build signals include successful operation generation and verifier compilation. Test signals include MLIR parse/print round trips, verifier failures for malformed operands, CUDA Fortran lowering tests, and CodeGen/translation tests for allocation, data transfer, kernel launch, shared memory, and stream casting.
