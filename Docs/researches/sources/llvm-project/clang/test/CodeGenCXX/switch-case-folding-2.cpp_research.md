# Research: sources/llvm-project/clang/test/CodeGenCXX/switch-case-folding-2.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/switch-case-folding-2.cpp`
Checks that switch/case folding preserves reachable side effects, object lifetime, hidden `break`, hidden variable scope, and unusual `case` placement in labels. The `nested_scopes`, `scope_fallthrough`, `hidden_break`, `hidden_var`, and `case_in_label` functions are the most instructive. This file is useful for auditing CFG simplification interactions with cleanup scopes and lexical scope lowering.
