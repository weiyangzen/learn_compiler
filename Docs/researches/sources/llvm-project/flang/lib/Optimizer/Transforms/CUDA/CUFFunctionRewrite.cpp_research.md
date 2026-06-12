# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CUDA/CUFFunctionRewrite.cpp

## Purpose
`CUFFunctionRewrite.cpp` rewrites selected CUDA Fortran intrinsic-like function calls into IR constants or simpler operations. In this file, it handles `on_device`.

## Important APIs/Data Structures
The pass is `CUFFunctionRewrite`. `CallConversion` rewrites `fir::CallOp` based on a string-to-generator map. The only mapping is `"on_device"` to `genOnDevice`.

## Control Flow
The pass applies `CallConversion` greedily. For a `fir.call` with callee `on_device`, `genOnDevice` asserts there are no arguments, tests whether the call is nested in a `gpu.module`, creates an i1 constant of 1 or 0, converts it to the call result type with `fir.convert`, and replaces the call. Calls that produce no replacement would be erased, though the current mapping returns a value.

## Dependencies
The file includes FIR type/codegen headers, FIR ops/types, data layout support, GPU dialect, pattern rewrite infrastructure, and LLVM debug support. The active logic uses FIR calls, FIR convert, arith constants, and GPU module ancestry.

## Integration Points
This pass lets CUDA Fortran code query whether it is being compiled in device context after device functions have been moved into the GPU module. It should run after enough CUDA outlining/module placement has occurred for `gpu::GPUModuleOp` ancestry to be meaningful.

## Risks
The implementation matches the bare callee root name `"on_device"`, so naming or mangling changes can break it. It asserts zero arguments instead of returning a match failure. The device test is based only on GPU module nesting, not CUDA procedure attributes outside the GPU module.

## Test/Build Signals
Tests should cover `on_device` in host and GPU module contexts, result type conversion, nonmatching calls, and assertion-avoiding valid arity. Build signals are minimal: FIR, GPU dialect, arith, and greedy rewrite support.
