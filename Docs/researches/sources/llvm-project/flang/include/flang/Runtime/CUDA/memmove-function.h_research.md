# Research: sources/llvm-project/flang/include/flang/Runtime/CUDA/memmove-function.h

## Purpose

This header declares CUDA-aware `memmove` and `memcpy` helper functions for host/device and device/device transfers.

## Important APIs/data structures

- `MemmoveHostToDevice`, `MemmoveDeviceToHost`, and `MemmoveDeviceToDevice` provide memmove-like transfer semantics.
- `MemcpyHostToDevice`, `MemcpyDeviceToHost`, and `MemcpyDeviceToDevice` provide memcpy-like transfer semantics.
- Each function takes destination pointer, source pointer, and byte count, returning the destination pointer.

## Control flow

Runtime memory-copy call sites choose the helper matching source and destination address spaces. The implementation performs the CUDA transfer and returns `dst`, preserving familiar C library copy function shape.

## Dependencies

The header includes `<cstddef>` and declares functions in `Fortran::runtime::cuda`. It does not include CUDA headers directly, leaving implementation details to source files.

## Integration points

- `memory.h` data-transfer APIs can use these helpers after deciding transfer direction.
- Lowered assignments, descriptor copies, and source allocation paths can route through these functions for byte movement.
- The function names separate transfer direction explicitly, reducing mode decoding at call sites.

## Risks

- Host/device direction must be selected correctly or CUDA copies can fail or corrupt data.
- Memmove overlap semantics may be nontrivial across device memory and depend on implementation.
- These APIs lack explicit stream parameters, so synchronization behavior is implementation-defined from this header alone.

## Test/build signals

Tests should copy bytes host-to-device, device-to-host, and device-to-device using both memcpy and memmove variants, including zero-byte copies and overlapping ranges where supported.
