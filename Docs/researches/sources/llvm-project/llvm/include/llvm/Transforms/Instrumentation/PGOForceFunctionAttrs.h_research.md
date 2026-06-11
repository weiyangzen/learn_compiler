# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOForceFunctionAttrs.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/PGOForceFunctionAttrs.h`
Purpose: declares a module pass that forces function attributes based on PGO cold-function policy. Key symbols: `PGOForceFunctionAttrsPass(PGOOptions::ColdFuncOpt)`, stored `ColdType`, `run`. Dependencies: `PGOOptions`. Integration: module-level attribute adjustment pass driven by global PGO policy. Risks/study notes: no other knobs are visible, so attribute forcing is coarse-grained and policy-enum based.
