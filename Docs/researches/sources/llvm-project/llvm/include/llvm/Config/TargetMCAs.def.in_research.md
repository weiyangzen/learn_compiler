# Research: sources/llvm-project/llvm/include/llvm/Config/TargetMCAs.def.in

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/Config/TargetMCAs.def.in`
Purpose: generated enumerator for targets with TargetMCA support.

Key symbols/config: caller must define `LLVM_TARGETMCA(TargetName)`; CMake fills `@LLVM_ENUM_TARGETMCAS@`. Integration role: same X-macro pattern as other LLVM target lists, likely used by `llvm-mca` registration/init code. Risks/study notes: comment formatting is inconsistent, but the API surface is just the macro gate plus generated expansion.
