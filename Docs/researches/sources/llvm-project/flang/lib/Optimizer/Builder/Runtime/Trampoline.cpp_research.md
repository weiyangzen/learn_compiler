# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Trampoline.cpp

## Purpose

`Trampoline.cpp` emits calls to runtime trampoline-pool routines. These routines create, adjust, and free callable trampoline handles used for boxed procedures with captured host state.

## Important APIs and Data Structures

- `fir::runtime::genTrampolineInit` calls `TrampolineInit(scratch, calleeAddress, staticChainAddress)` and returns an opaque handle.
- `fir::runtime::genTrampolineAdjust` calls `TrampolineAdjust(handle)` and returns a callable address.
- `fir::runtime::genTrampolineFree` calls `TrampolineFree(handle)` and returns no value.
- The main values are raw pointer-like MLIR values for scratch storage, callee address, static-chain/closure address, trampoline handle, and adjusted callable address.

## Control Flow

Each helper resolves the corresponding runtime function, adapts arguments to the runtime `FunctionType`, and emits a `fir.call`. `Init` and `Adjust` return the first call result; `Free` emits a side-effecting call only.

## Dependencies

The file depends on `Trampoline.h`, `FIRBuilder.h`, `RTBuilder.h`, and runtime declarations from `flang/Runtime/trampoline.h`.

## Integration Points

`CodeGen/BoxedProcedure.cpp` uses these helpers when the boxed procedure pass is configured for safe runtime trampolines. `genTrampolineInit` creates a handle for an internal procedure plus host link, `genTrampolineAdjust` produces the function pointer stored in place of `fir.emboxproc`, and `genTrampolineFree` is inserted before function returns.

## Risks

The pointer types and lifetime discipline must match the runtime trampoline pool ABI. Handles returned by `Init` must dominate all `Free` insertions and must not be freed before the callable address is no longer used. Missing `Free` calls leak trampoline resources, while extra frees can invalidate function pointers.

## Test and Build Signals

Build signals include availability of trampoline runtime declarations and successful linking of safe-trampoline builds. Test signals include procedure pointer tests for internal procedures capturing host variables, IR checks for init/adjust/free emission, and runtime tests that exercise multiple returns and repeated emboxing in one host function.
