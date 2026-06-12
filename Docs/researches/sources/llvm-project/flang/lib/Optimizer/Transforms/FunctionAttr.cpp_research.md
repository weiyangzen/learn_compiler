# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/FunctionAttr.cpp

## Purpose
`FunctionAttr.cpp` is a configurable function pass that adds aliasing, capture, and LLVM function-property attributes to `func.func` operations. It prepares attributes so later `convert-func-to-llvm` lowering recognizes and transfers them to `llvm.func`.

## Important APIs/Data Structures
- `FunctionAttrPass` is generated from `FunctionAttrBase` and accepts `fir::FunctionAttrOptions`.
- `getLlvmFuncPropertyAttrName` prefixes LLVM function property names with `llvm.`.
- Pass options control no-capture/no-alias insertion and LLVM properties such as frame pointer kind, instrumentation hooks, no-signed-zeros FP math, reciprocal estimates, preferred vector width, and sample-profile use.

## Control Flow
The pass examines the current function name with `NameUniquer` and decides whether argument no-capture/no-alias inference applies: module procedures or defined functions that are not `BIND(C)` are eligible. It walks argument types and adds `llvm.nocapture` to non-target/asynchronous/volatile FIR reference arguments and both `llvm.nocapture` and `llvm.noalias` to non-pointer references or box descriptor arguments, subject to pass options. It then sets requested LLVM function properties on the function using the `llvm.`-prefixed attribute names.

## Dependencies
The file depends on FIR op support and internal names, MLIR LLVM dialect attribute APIs, `func.func`, and generated pass options.

## Integration Points
This pass runs before func-to-LLVM conversion so attributes are visible to the lowering that creates `llvm.func`. It encodes Flang-specific Fortran aliasing knowledge for FIR references and boxes while respecting BIND(C), target, asynchronous, volatile, and pointer semantics.

## Risks
Incorrect alias or capture inference can miscompile code, so the exclusions for BIND(C), pointer, target, asynchronous, and volatile arguments are critical. LLVM property names must use the prefixed spelling or later lowering will ignore them. Any new FIR argument attributes affecting aliasing need to be included in the inference.

## Test/Build Signals
Tests should cover module functions, declarations, BIND(C), pointer/reference/box arguments, target/asynchronous/volatile exclusions, and each configurable LLVM property. Build signals include attributes surviving conversion to LLVM dialect with the intended names.
