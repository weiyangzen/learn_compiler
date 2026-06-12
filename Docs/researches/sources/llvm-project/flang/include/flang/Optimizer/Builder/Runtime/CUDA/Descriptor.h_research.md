# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/CUDA/Descriptor.h

## Purpose
`Runtime/CUDA/Descriptor.h` declares CUDA-specific runtime descriptor helpers for Flang lowering. It supports syncing a global double descriptor and validating descriptor sections for contiguity.

## Important APIs/Data Structures
The namespace is `fir::runtime::cuda`. `genSyncGlobalDescriptor` emits a runtime call for the descriptor referenced by `hostPtr`. `genDescriptorCheckSection` emits a runtime call that checks a descriptor section and raises an error if it is not contiguous.

## Control Flow
CUDA-aware lowering passes pass host descriptor pointers or descriptor values to these helpers at points where host/device descriptor state must be synchronized or where a section must satisfy contiguity requirements before use.

## Dependencies
The header includes `mlir/IR/Value.h` and forward declares `mlir::Location` and `fir::FirOpBuilder`. It belongs to the FIR runtime builder layer but is partitioned under the CUDA namespace.

## Integration Points
The helpers integrate CUDA Fortran lowering with runtime descriptor management, especially global/device descriptor synchronization and contiguity checks before device operations.

## Risks
Descriptor synchronization is target-runtime sensitive. Passing the wrong host pointer or descriptor can desynchronize host/device views. Contiguity checks must be inserted where required without rejecting valid sections unnecessarily.

## Test/Build Signals
Signals include CUDA Fortran lowering tests for global descriptors and array sections requiring contiguity. Build coverage needs CUDA-enabled configurations because non-CUDA paths may not instantiate these declarations.
