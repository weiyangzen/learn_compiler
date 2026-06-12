# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/CUDA/Descriptor.cpp

## Purpose

This file emits FIR calls to CUDA Fortran descriptor runtime helpers. It handles synchronization of global descriptors and descriptor section checking.

## Important APIs/data structures

The two exported APIs are `fir::runtime::cuda::genSyncGlobalDescriptor` and `fir::runtime::cuda::genDescriptorCheckSection`. Both use CUDA runtime keys, source filename/line operands, `fir::runtime::createArguments`, and `fir::CallOp`.

## Control flow

Each helper fetches the CUDA runtime callee, reads the expected function type, builds source location values at the ABI-prescribed argument positions, adapts the descriptor or host pointer argument, and emits a call.

## Dependencies

The file depends on `Runtime/CUDA/Descriptor.h`, `FIRBuilder.h`, `RTBuilder.h`, and `flang/Runtime/CUDA/descriptor.h`. It uses `Fortran::runtime::cuda` runtime keys.

## Integration points

CUDA Fortran lowering uses these helpers when host-side descriptor state must be synchronized with runtime-managed CUDA descriptor state or checked for section validity. The helpers are small boundaries between FIR descriptor lowering and the CUDA runtime ABI.

## Risks

The argument order is ABI-sensitive, especially the source location positions. The helpers do not inspect descriptor shape or address validity; callers must ensure they pass the correct host pointer or descriptor value. They also assume CUDA runtime support is linked when emitted.

## Test/build signals

CUDA descriptor lowering tests should check that calls to `CUFSyncGlobalDescriptor` and `CUFDescriptorCheckSection` are emitted with source location operands. Build signals include successful compilation when CUDA runtime headers and keys are enabled.
