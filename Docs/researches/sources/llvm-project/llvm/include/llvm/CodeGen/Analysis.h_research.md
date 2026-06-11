# Research: sources/llvm-project/llvm/include/llvm/CodeGen/Analysis.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/Analysis.h`
- Purpose: declares target/codegen-oriented IR analysis helpers used during lowering and tail-call reasoning.
- Important symbols: aggregate decomposition helpers (`ComputeLinearIndex`, `ComputeValueTypes`, `ComputeValueVTs`, `computeValueLLTs`); compare-condition conversion helpers; tail-call eligibility functions; `funcReturnsFirstArgOfCall`; `getEHScopeMembership`.
- Dependencies/integration: bridges IR types/instructions with SelectionDAG/GlobalISel types (`EVT`, `LLT`, `ISD::CondCode`) and target-lowering interfaces.
- Risks/study notes: many APIs have offset overload pairs for scalable vs fixed offsets; tail-call helpers separate position checks from attribute/return-type checks, so callers usually need the full sequence.
