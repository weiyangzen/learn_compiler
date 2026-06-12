# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/FunctionFiltering.cpp

## Purpose
This pass filters and rewrites functions when compiling an OpenMP offload module for the target device. It removes host-only functions and rewrites host functions that contain target regions so only device-relevant target operations and their necessary operands remain.

## Important APIs and Data Structures
- `FunctionFilteringPass` derives from generated `FunctionFilteringPassBase`.
- `checkDeviceImplementationStatus` reports TODO errors for unsupported GPU reductions of dynamically shaped arrays by reference.
- `collectRewrite` overloads gather values, `omp.map.info` operations, and dependent map members in dependency-preserving order.
- `rewriteHostFunction(func::FuncOp)` performs the main host-function region rewrite.
- Key IR types include `omp::OffloadModuleInterface`, `omp::DeclareTargetInterface`, `func::FuncOp`, `omp::TargetOp`, `omp::MapInfoOp`, `hlfir::DeclareOp`, and `fir::BoxOffsetOp`.

## Control Flow
`runOnOperation` exits unless the operation is a target-device offload module. It walks functions, detects whether each contains an `omp.target`, reads its declare-target device type, removes uses/calls of host-only functions, erases host-only functions without target regions, and rewrites host functions that still contain target operations. After filtering, it checks for unsupported device features.

`rewriteHostFunction` collects target operations, normalizes target-data block-argument uses, creates a temporary clone of the function shell, moves required `omp.map.info` operations and dependencies into the new region, removes target operands unused by device codegen, creates placeholder values for operands that must remain structurally valid, moves target operations to the end, returns undefined values for function results, replaces the original region, and erases the temporary clone.

## Dependencies
The pass depends on FIR dialect support, HLFIR ops, OpenMP pass declarations, MLIR func/OpenMP dialects and interfaces, symbol-table behavior, and Flang TODO diagnostics.

## Integration Points
It is part of the OpenMP offload split pipeline. It prepares target-device modules by deleting host code and leaving target regions with enough scaffolding for later MLIR-to-LLVM/OpenMP device codegen. It also coordinates with declare-target metadata and map-info finalization by preserving relevant map operations.

## Risks
The rewrite is tightly coupled to the shape of Flang-generated MLIR and to the current operand list of `omp.target`, as noted by in-file comments. Unsupported `var_ptr_ptr` definitions fail unless they are `fir.box_offset`. Placeholder generation is intentionally semantically fake because host-only code is discarded later; running the rewritten host shell would be invalid. Missing a dependency can produce broken target code or verifier failures.

## Test and Build Signals
The pass builds in `FlangOpenMPTransforms`. Tests should cover device module filtering, host-only function erasure, call-result replacement with `fir.undefined`, internal procedure host-symbol cleanup, map-info dependency preservation, target-data block argument replacement, placeholder generation for boxchar and reference values, and GPU TODO diagnostics for unsupported reductions.
