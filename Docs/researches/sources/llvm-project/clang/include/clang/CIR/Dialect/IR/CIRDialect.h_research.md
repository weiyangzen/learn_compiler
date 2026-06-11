# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRDialect.h

Source group: `group-004798-4aaf0892e3c6`
Grouped report: `Docs/researches/groups/group-004798-4aaf0892e3c6_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIRDialect.h`
- Purpose: top-level public C++ header for the CIR dialect and generated op classes.
- Important symbols/config: helper declarations `buildTerminatedBody(...)`, `getRecordLayout(...)`; includes for CIR attrs/types/interfaces; generated inclusions `CIROpsDialect.h.inc` and `CIROps.h.inc`; global aliases `BuilderCallbackRef` and `BuilderOpStateCallbackRef`.
- Dependencies: MLIR dialect/op/interface headers plus CIR-generated attrs/types/ops.
- Integration role: canonical include for code manipulating CIR ops and dialect services.
- Risks: `getRecordLayout` asserts if module metadata is missing, so consumers rely on module-level `cir.record_layouts` being populated correctly.
- Study notes: lightweight facade; most behavior is generated or implemented elsewhere.
