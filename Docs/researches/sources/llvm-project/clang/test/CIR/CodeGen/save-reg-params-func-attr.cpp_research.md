# Research: sources/llvm-project/clang/test/CIR/CodeGen/save-reg-params-func-attr.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/save-reg-params-func-attr.cpp`
Purpose: checks that `-msave-reg-params` attaches a function attribute to definitions but not to call sites. Important symbols/config are the driver flag `-msave-reg-params`, function `func`, caller `caller`, and the LLVM attribute string `"save-reg-params"`. Integration role: this is a function-attribute propagation test spanning CIR and LLVM lowering. Risks/study notes: attribute leakage onto calls would be semantically wrong and is explicitly blocked by the checks.
