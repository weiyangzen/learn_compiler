# Research: sources/llvm-project/llvm/include/llvm/Config/TargetExegesis.def.in

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/Config/TargetExegesis.def.in`
Purpose: CMake-generated macro list of targets that support `llvm-exegesis` in this build.

Key symbols/config: requires caller-defined `LLVM_EXEGESIS(TargetName)`, expands `@LLVM_ENUM_EXEGESIS@`, then undefines the macro to avoid leakage. Dependency/integration: included by consumers that want build-time target enumeration without hardcoding target names. Risks/study notes: comments contain typos (`EXEGISIS`, `exegsis`), but the real contract is the macro name and generated substitution token.
