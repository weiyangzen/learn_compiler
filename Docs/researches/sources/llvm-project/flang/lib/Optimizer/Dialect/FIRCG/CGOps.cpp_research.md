# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/FIRCG/CGOps.cpp

## Purpose
This file defines the FIR codegen dialect implementation and selected helpers for extended codegen operations. The FIRCG dialect holds lowered descriptor/addressing operations used just before LLVM conversion.

## Important APIs/Data Structures
The main type is `fir::FIRCodeGenDialect`, constructed with the namespace `fircg` and generated operation list. Helper methods include `fir::cg::XEmboxOp::getOutRank`, `XReboxOp::getOutRank`, `XReboxOp::getRank`, and `XArrayCoorOp::getRank`.

## Control Flow
The constructor registers generated operations. The destructor anchors the vtable. Rank helpers inspect slice operands, result types, box operand types, or shape operands to compute descriptor rank information for codegen ops.

## Dependencies
The file depends on FIRCG operation headers, FIR dialect operations, and FIR type helpers. Generated op declarations and definitions are included from `CGOps.cpp.inc`.

## Integration Points
`PreCGRewrite.cpp` produces `fircg.ext_embox`, `fircg.ext_rebox`, `fircg.ext_array_coor`, and declare-like operations in this dialect. Later codegen lowering consumes rank helpers to generate descriptor and address calculations.

## Risks
Rank helpers assume sequence types are discoverable through pointer or box element types. Incorrect slice output-rank computation or fallback to shape size would mis-lower array descriptors and element addresses.

## Test/Build Signals
Tests should cover FIRCG op construction and rank queries for sliced embox, rebox from boxes and scalars, and array coordinate ops with box and non-box memrefs. Build signals include successful generation of `CGOps.cpp.inc`.
