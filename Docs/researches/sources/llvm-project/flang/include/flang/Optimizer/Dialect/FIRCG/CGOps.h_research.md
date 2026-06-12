# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIRCG/CGOps.h

## Purpose

`CGOps.h` exposes generated C++ declarations for the FIR CodeGen dialect operations.

## Important APIs and Data Structures

The header includes FIR attributes, FIR types, MLIR func ops, and generated `FIRCG/CGOps.h.inc`.

## Control Flow

There is no local control flow. CodeGen rewrite and FIR-to-LLVM conversion code include this header to construct or match generated FIRCG operations.

## Dependencies

Dependencies include FIR attribute/type declarations, MLIR func operation declarations, and TableGen-generated FIRCG op declarations.

## Integration Points

The FIRCG dialect is a transient CodeGen dialect used before lowering to LLVM IR. Its operations are generated from `CGOps.td` and referenced by pre-CodeGen rewrite and conversion passes.

## Risks

Generated include ordering must be correct. Because FIRCG ops are internal conversion artifacts, exposing them outside CodeGen paths could make pipelines depend on transient IR.

## Test/Build Signals

Build signals include generation of `CGOps.h.inc` and successful compilation of CodeGen users. Test signals include pre-CodeGen rewrite tests that emit FIRCG operations and subsequent lowering tests that consume them.
