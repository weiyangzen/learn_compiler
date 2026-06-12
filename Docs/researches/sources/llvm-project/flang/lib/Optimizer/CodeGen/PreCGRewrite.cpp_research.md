# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/PreCGRewrite.cpp

## Purpose
This file implements the `CodeGenRewrite` pass, a pre-codegen normalization that rewrites high-level FIR descriptor/addressing operations into FIR codegen dialect extended operations. It gathers shape, shift, slice, substring, and type parameter operands into codegen-friendly forms.

## Important APIs/Data Structures
Important helpers are `populateShape`, `populateShapeAndShift`, `populateShift`, and `emitOptionalBoxGuard`. Rewrite patterns include `EmboxConversion`, `ReboxConversion`, `ArrayCoorConversion`, `DeclareOpConversion`, and `DummyScopeOpConversion`. The resulting target ops include `fircg.ext_embox`, `fircg.ext_rebox`, `fircg.ext_array_coor`, and `fircg.ext_declare`.

## Control Flow
The pass declares `fir.array_coor`, `fir.rebox`, `fir.declare`, and `fir.dummy_scope` illegal, and makes `fir.embox` dynamically legal only when no rewrite is needed. Optional embox/rebox operations are guarded with explicit presence checks that branch to either a rewritten box or `fir.absent`. After partial conversion, `simpleDCE` erases trivially dead shape/shift/slice producers.

## Dependencies
The file depends on FIR, FIRCG, FIR type helpers, FIR context support, MLIR control-flow operations, dialect conversion, iterator utilities, and generated pass definitions from `CGPasses.h.inc`.

## Integration Points
`fir::populatePreCGRewritePatterns` exposes the pattern set to other pipelines. The pass is a prerequisite for FIR-to-LLVM lowering because the FIRCG extended ops encode descriptor metadata explicitly. It also honors the `preserveDeclare` pass option by either dropping `fir.declare` or lowering it to `fircg.ext_declare`.

## Risks
The rewrites assume shape, shift, and slice operands are produced by expected FIR ops. Unknown producers cause failures or assertions. Optional rewrites split blocks and introduce branches, so dominance and insertion points are sensitive. Preserving declare currently has a FIXME for Fortran and CUDA attributes.

## Test/Build Signals
Build signals include generated FIRCG op support and pass generation. Tests should inspect FIR-to-FIRCG conversion for static and dynamic shapes, optional descriptors, slices, substrings, dummy scope removal, and dead shape cleanup after conversion.
