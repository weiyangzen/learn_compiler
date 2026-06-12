# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/SetRuntimeCallAttributes.cpp

## Purpose

This file implements a pass that annotates `fir.call` operations targeting Fortran runtime functions with LLVM-oriented call attributes. The attributes describe memory effects, `nosync`, and `nocallback` behavior so downstream LLVM optimization can reason more aggressively about runtime calls.

## Important APIs and data structures

The pass class is `SetRuntimeCallAttributesPass`, derived from `fir::impl::SetRuntimeCallAttributesBase`.

`RuntimeFunction` is the central descriptor. It stores the runtime function key/name and function pointers that generate memory, nosync, and nocallback attributes.

Template descriptor families are `MemoryAttrDesc`, `NosyncAttrDesc`, and `NocallbackAttrDesc`. The defaults apply generic memory inference, always `llvm.nosync`, and always `llvm.nocallback`. `NocallbackAttrDesc` has a conservative specialization for derived-type and namelist IO calls that may call user code.

The static `runtimeFuncsTable` is populated from `RuntimeFunctions.inc` using `KNOWN_IO_FUNC` and `KNOWN_RUNTIME_FUNC`, then wrapped in `Fortran::common::StaticMultimapView`.

## Control flow

`SetRuntimeCallAttributesPass::runOnOperation` skips function declarations, creates a `mlir::SymbolTableCollection`, walks `fir::CallOp` operations, and calls `setRuntimeCallAttributes`.

`setRuntimeCallAttributes` resolves the call target through `CallOpInterface`, requires the callee to be a `func.func` marked with FIR's runtime unit attribute, looks up the callee name in `runtimeFuncs`, and applies generated attributes. Memory attributes are stored under FIR's call memory attribute name; nosync and nocallback are attached as LLVM-named unit attributes.

`getGenericMemoryAttr` inspects argument types. If no argument can indirectly access arbitrary memory, it returns an LLVM memory effects attribute with no mod/ref for other memory and errno/target memories, and mod/ref for argument and inaccessible memory. If indirect memory access is possible through boxes, nontrivial references, or LLVM pointers, it returns an empty attribute.

## Dependencies

The file depends on Flang runtime name generation (`RTBuilder.h`, IO runtime names), FIR dialect support, internal names, `RuntimeFunctions.inc`, MLIR LLVM attributes, and the static multimap helper.

## Integration points

This pass should run after runtime calls have been created and their callee declarations are marked with FIR's runtime attribute. It is not intended to annotate argument or result attributes, only call-wide properties. Its output must survive later FIR-to-LLVM lowering for LLVM backend optimizations to benefit.

## Risks

The default `nosync` and `nocallback` assumptions are broad. Runtime functions that synchronize or call user code must be explicitly specialized, or the pass could mislead later optimizations. The generic memory inference is conservative for indirect memory, but comments acknowledge it may still be incorrect for some runtime calls.

The lookup table must stay sorted and complete. New runtime functions that are not included get no attributes; incorrectly included functions may get unsafe defaults.

## Test and build signals

Tests should verify recognized runtime calls receive memory, nosync, and nocallback attributes; derived-type and namelist IO calls omit nocallback; unmarked or unknown callees are ignored; and calls with boxes or pointers get conservative memory treatment. Build signals include generated `RuntimeFunctions.inc`, FIR runtime attribute naming, and `StaticMultimapView::Verify`.
