# Research: sources/llvm-project/flang-rt/lib/cuda/registration.cpp

## Purpose

`registration.cpp` wraps CUDA fat-binary, function, variable, external variable, managed variable, and module initialization registration APIs.

## Important APIs/Data Structures

`CUFRegisterModule`, `CUFRegisterFunction`, `CUFRegisterVariable`, `CUFRegisterExternalVariable`, `CUFRegisterManagedVariable`, and `CUFInitModule` are exported. It declares CUDA runtime registration symbols such as `__cudaRegisterFatBinary` and `__cudaRegisterFunction`.

## Control Flow

The module registration entry registers a fat binary and finalizes it. Function and variable entries forward host/device symbol names to CUDA registration APIs. External variables use `__cudaRegisterHostVar` so device globals bind to host-resident storage. Managed variables use CUDA managed-var registration.

## Dependencies

It depends on CUDA registration/common headers, `Terminator`, and CUDA runtime registration ABI declarations.

## Integration Points

Generated CUDA Fortran module initialization code calls these wrappers to make kernels and globals visible to CUDA before launches or descriptor synchronization.

## Risks

These functions rely on CUDA's private-looking registration ABI and exact symbol names. External-variable registration assumes HMM/ATS behavior for host storage access. Size and symbol pointer mismatches can cause late CUDA failures.

## Test/Build Signals

Build signals are successful linkage against CUDA registration symbols. Runtime signals include modules initializing, registered kernels launching, globals resolving with `cudaGetSymbolAddress`, and external/managed variables visible to device code.
