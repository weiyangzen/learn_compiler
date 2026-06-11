# Research: sources/llvm-project/clang/test/CIR/CodeGen/optsize-func-attr.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/optsize-func-attr.cpp`
Purpose: checks function and call-site `optsize`/`minsize` attributes under `-Os` and `-Oz`, and their suppression on `optnone`.  
Important symbols/configuration: `normal`, `optnone`, and `caller`; CIR should attach `optsize` and additionally `minsize` under `-Oz`, but neither on `optnone`.  
Dependencies/integration role: connects global optimization mode to emitted function attributes while honoring source-level opt-out.  
Risks/study notes: call-site attributes are also checked, so regressions can appear even if function definitions look correct.
