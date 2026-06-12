# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/MemoryAllocation.cpp

## Purpose

This file implements the FIR memory allocation optimization pass that can move selected `fir.alloca` stack allocations to heap allocations. Its main use is to avoid stack pressure from large arrays and runtime-sized arrays by replacing stack allocation with `fir.allocmem` plus matching `fir.freemem`.

## Important APIs and data structures

The pass class is `MemoryAllocationOpt`, derived from `fir::impl::MemoryAllocationOptBase`. It uses `fir::MemoryAllocationOptOptions`, which includes `dynamicArrayOnHeap` and `maxStackArraySize`.

Important helpers are `keepStackAllocation`, `genAllocmem`, and `genFreemem`. The file delegates the hard rewriting and deallocation placement to `fir::replaceAllocas` from `MemoryUtils.cpp`.

The constant `unlimitedArraySize` represents the default command-line state where array size does not trigger heap movement.

## Control flow

The pass constructors seed options from defaults, explicit constructor parameters, or a provided options struct. `useCommandLineOptions` overlays command-line pass options if present.

`runOnOperation` skips function declarations, computes the effective options, builds a predicate that returns true for `fir.alloca` operations that should be replaced, and invokes `fir::replaceAllocas`. `keepStackAllocation` returns false for dynamic allocas when `dynamicArrayOnHeap` is enabled and for constant-size sequence allocations whose element count exceeds `maxStackArraySize`.

When an alloca is replaced, `genAllocmem` creates a `fir.allocmem` with the same allocated type, unique name, bind(C) name, type parameters, and shape operands. `genFreemem` emits `fir.freemem` at deallocation points selected by the shared utility.

## Dependencies

The pass depends on FIR dialect operations and types, `MemoryUtils.h`, MLIR function ops, diagnostics, pass infrastructure, and dialect conversion support. It also relies on FIR sequence-type helpers to identify static and dynamic array shapes.

## Integration points

This is a function-level allocation policy pass. It integrates with `MemoryUtils.cpp` through callback-based rewriting, letting this file decide which stack allocations should move to heap while the utility determines safe deallocation points and replaces uses.

It complements `StackArrays.cpp`, which performs the opposite optimization for heap temporaries proven safe to move back to stack.

## Risks

The threshold is based on element count, not byte size. The source has a TODO to use data layout, because large scalar derived types and element-size differences are not captured by the current heuristic. Integer overflow or suspicious non-positive element counts cause the code to keep stack allocation, which is conservative but may miss optimization opportunities.

Correctness depends on `fir::replaceAllocas` finding valid deallocation points. If it cannot reason about a region, the replacement may be skipped. The generated heap allocation preserves key operands and names but changes allocation lifetime and failure behavior compared with stack allocation.

## Test and build signals

Tests should cover dynamic arrays moved to heap, static arrays above and below the threshold, declarations skipped, shape and type parameter preservation, and inserted `fir.freemem` at function and region exits. Build signals include the generated pass option fields from `Passes.td` via `Passes.h.inc` and linkage with the `MemoryUtils` helper implementation.
