# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/TargetRewrite.cpp

## Purpose
This file implements `TargetRewritePass`, which rewrites FIR function signatures, call sites, dispatches, GPU launches, and function-address operations so target ABI decisions are explicit before lowering to LLVM.

## Important APIs/Data Structures
`FixupTy` records signature-body repair actions such as `ArgumentAsLoad`, `ArgumentType`, `CharPair`, `ReturnAsStore`, `ReturnType`, `Split`, `Trailing`, and `TrailingCharProc`. The pass uses `CodeGenSpecifics::Marshalling` from `Target.cpp`, helper methods such as `convertValueInMemory`, `rewriteCallOperands`, `convertCallOp`, `convertAddrOp`, and templated `convertSignature`.

## Control Flow
`runOnOperation` applies forced target options, ensures a data layout, builds `CodeGenSpecifics`, rewrites function signatures, then walks operations to rewrite non-portable calls, dispatches, GPU launches, and `fir.address_of`. Signature conversion computes new result and argument lists, stores fixups, edits function bodies by inserting loads/stores/emboxes/tuples, updates function types, and restores shifted attributes.

## Dependencies
The file depends on FIR builder and type helpers, character tuple utilities, target ABI modeling, FIR context target attributes, data layout support, GPU and LLVM dialects, MLIR dialect conversion infrastructure, and generated pass definitions.

## Integration Points
It consumes `CodeGenSpecifics` and feeds later FIR-to-LLVM conversion with ABI-shaped FIR. It preserves CUDA procedure attributes on rewritten GPU launch operations and adds LLVM attributes such as `byval`, `sret`, `align`, `zeroext`, `signext`, and `llvm.nest`.

## Risks
This pass mutates both declarations and bodies, so argument index shifts and saved attributes are high-risk. Stack save/restore insertion must bracket temporary allocas correctly. Indirect calls, character procedure tuples, dispatch pass-argument positions, GPU attribution trailing arguments, and multiple results are sensitive paths; multiple results are still TODO.

## Test/Build Signals
Tests should inspect rewritten signatures and call sites for complex, character, record, small integer C interop, indirect calls, dispatch, `fir.address_of`, GPU kernels, and host association arguments. Build signals include generated pass availability and target/data-layout APIs compiling.
