# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/RematerializeFIRBoxOps.cpp

## Purpose
This file implements `RematerializeFIRBoxOpsPass`, which clones selected FIR box-producing operations into OpenMP outlined regions. The goal is to prevent hidden LLVM-dialect allocas created by FIR-to-LLVM conversion from being shared outside outlined functions.

## Important APIs/Data Structures
Key predicates are `isRematerializationRegionOp`, `isBoxConvert`, `shouldRematerialize`, and `canRematerializeDefInRegion`. `cloneRematerializedValue` recursively clones rematerializable dependencies. `RematerializationSite` records an operation and operands that need replacement.

## Control Flow
The pass first collects operations implementing `mlir::omp::OutlineableOpenMPOpInterface`. For each region owner, it walks nested operations but skips nested rematerialization regions. It identifies operands whose defining ops are in ancestor regions and are rematerializable. At each use, it clones dependencies and the defining operation near the use, rewrites operands to cloned values, and erases original operations if they become unused.

## Dependencies
The pass depends on FIR dialect operations, OpenMP dialect interfaces, MLIR IR mapping, pattern rewriting, side-effect interfaces, and LLVM ADT utilities. It uses generated pass definitions from `CGPasses.h.inc`.

## Integration Points
This pass must run after FIR box operations exist and before FIR-to-LLVM conversion. It must not be followed by MLIR CSE before FIR-to-LLVM because CSE would undo the rematerialization and reintroduce unsafe sharing.

## Risks
Correctness relies on `fir.embox`, `fir.rebox`, and box-to-box `fir.convert` being side-effect-free or pure. It intentionally rematerializes some non-speculatable values at use sites, relying on dominance and execution conditions. Missing a box-like dependency can still leave hidden allocas outside outlined regions.

## Test/Build Signals
Tests should cover OpenMP outlined regions using `fir.embox`, `fir.rebox`, and box conversions defined outside the region, including nested outlineable regions. Expected IR should show cloned FIR operations inside the outlined region and unused originals erased only when safe.
