# Research: sources/llvm-project/clang/test/Driver/mfunction-return.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mfunction-return.c`
Purpose: tests parsing and last-option-wins semantics for `-mfunction-return=` and the invalid bare `-mfunction-return` form. Important accepted values here are `keep` and `thunk-extern`. Integration role: protects command-line parsing and forwarding for return-thunk hardening controls. Study note: this is a driver syntax test, not a mitigation semantics test.
