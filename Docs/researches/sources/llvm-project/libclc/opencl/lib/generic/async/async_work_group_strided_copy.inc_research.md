# Research: sources/llvm-project/libclc/opencl/lib/generic/async/async_work_group_strided_copy.inc

## Purpose
Implements generic async strided copy with explicit source/destination stride loops.

## Important APIs/Data Structures
Important entry points/data structures are functions `async_work_group_strided_copy`; macros `__CLC_STRIDED_COPY(dst, src, num_gentypes, dst_stride, src_stride)`.

## Control Flow
Control flow uses straightforward loops over element counts, copies values between source and destination address spaces, and returns or ignores the event token expected by the OpenCL async API.

## Dependencies
It depends on libclc type, overload, and gentype macros.

## Integration Points
It is included by OpenCL `.cl` frontend files listed from `opencl/lib/generic/CMakeLists.txt`, contributing public OpenCL builtin implementations.

## Risks
Primary risks are macro-expanded code can compile for one type or vector width while failing for another.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths.
