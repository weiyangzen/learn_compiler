# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenMPRuntime.cpp

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenMPRuntime.cpp`
- Purpose: implements CIR-side OpenMP target-device emission policy and `omp.declare_target` attachment.
- Important symbols:
  - `convertDeviceType` and `convertCaptureClause` map Clang declare-target attrs to MLIR OpenMP interface enums.
  - `isAssumedToBeNotEmitted` suppresses host/nohost mismatches based on current device compilation mode.
  - `containsTargetRegion` recursively scans statements for target execution directives.
  - `emitTargetFunctions`, `emitTargetGlobalVariable`, `emitTargetGlobal`, `markAsGlobalTarget` decide whether globals/functions should be emitted or skipped.
  - `emitDeclareTargetFunction` sets `DeclareTargetInterface` attributes on emitted `cir.func`.
- Dependencies: `CIRGenModule`, Clang OpenMP AST attrs/directives, MLIR OpenMP dialect/interfaces, `cir::FuncOp`.
- Integration role: enforces device-side emission filtering before function/global lowering and decorates CIR functions with OpenMP target metadata.
- Risks:
  - Several behaviors are NYI: indirect declare target, link-clause globals, unified shared memory deferral.
  - `containsTargetRegion` is a recursive tree walk; correctness of device emission for host functions depends on this heuristic.
  - `alreadyEmittedTargetDecls` is stateful and affects transitive emission decisions.
- Study notes: the return convention is inverted from ordinary “should emit” APIs: many methods return `true` when the decl should be skipped.
