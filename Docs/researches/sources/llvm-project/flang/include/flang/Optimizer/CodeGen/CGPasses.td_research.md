# Research: sources/llvm-project/flang/include/flang/Optimizer/CodeGen/CGPasses.td

## Purpose

`CGPasses.td` defines Flang optimizer CodeGen pass declarations for MLIR TableGen. These definitions generate pass option structs, registration hooks, and C++ declarations consumed by `CodeGen.h`.

## Important APIs and Data Structures

Passes include `FIRToLLVMLowering`, `CodeGenRewrite`, `RematerializeFIRBoxOpsPass`, `TargetRewritePass`, `BoxedProcedurePass`, and `LowerRepackArraysPass`. Important options cover target triple/layout/CPU/features, TBAA, type descriptor renaming, declaration preservation, ABI conversion toggles, thunks, safe trampolines, and repack lowering.

## Control Flow

MLIR TableGen reads pass definitions and emits C++ pass declarations. Runtime pass execution is defined in implementation files, but this file controls pass names, operation anchors, dependent dialects, options, statistics, and constructor references.

## Dependencies

It includes `mlir/Pass/PassBase.td` and names FIR, FIRCG, LLVM, DLTI, func, arith, cf, and OpenMP dialect dependencies.

## Integration Points

Generated `CGPasses.h.inc` is included by `CodeGen.h` for declarations and registration. Command-line pipelines use the declared pass names such as `fir-to-llvm-ir`, `cg-rewrite`, and `target-rewrite`.

## Risks

Pass option names are command-line interface, so changes can break users and tests. Dependent dialect omissions can cause pass pipeline failures. Constructor names must match C++ implementations. Target-forcing options affect ABI-sensitive lowering.

## Test/Build Signals

Build signals include successful `mlir_tablegen` generation and C++ compilation of generated pass classes. Test signals include pass-pipeline parsing, option parsing, and CodeGen lit tests that exercise each pass and its dialect dependencies.
