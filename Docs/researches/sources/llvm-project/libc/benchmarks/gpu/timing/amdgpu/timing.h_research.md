# Research: sources/llvm-project/libc/benchmarks/gpu/timing/amdgpu/timing.h

## Purpose
This header implements AMDGPU cycle timing helpers for latency and throughput benchmarking.

## Important APIs/Data Structures
It defines `overhead()`, unary and binary `latency()` templates, unary and binary `throughput_baseline()` templates, and unary and binary `throughput()` templates.

## Control Flow
The helpers use `gpu::processor_clock()`, atomic fences, volatile storage, and AMDGPU inline assembly constraints to force ordering and value use. Throughput helpers measure a baseline loop several times, then subtract the best baseline from a loop that calls the function under test.

## Dependencies
It depends on libc stdint proxy, libc C++ algorithm/array/atomic/type traits, GPU utilities, macro attributes/config, and AMDGPU inline assembly support.

## Integration Points
The architecture selector includes this header for AMDGPU targets, and GPU ctype/math benchmark functions call its `latency()` and `throughput()` APIs through `LIBC_NAMESPACE`.

## Risks
The code is sensitive to compiler scheduling, register constraints, result types, and clock semantics. Comments note the need to preserve a hard-coded dependency balance, so refactors can alter measurements.

## Test/Build Signals
AMDGPU benchmark compilation validates inline assembly constraints; runtime signal is nonzero, stable cycle measurements after baseline subtraction.
