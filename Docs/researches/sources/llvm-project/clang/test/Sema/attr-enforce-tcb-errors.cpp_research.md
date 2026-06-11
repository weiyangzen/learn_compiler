# Research: sources/llvm-project/clang/test/Sema/attr-enforce-tcb-errors.cpp

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-enforce-tcb-errors.cpp`
Purpose: error-focused C++ test for `enforce_tcb` and `enforce_tcb_leaf`. Important cases cover wrong subject kind, wrong arity/type, mutual exclusion for the same TCB identifier, separate-redeclaration conflicts, opposite ordering, and mixed-identifier coexistence. Integration role: protects attribute parsing/merging and the policy-analysis setup before actual call-site warnings are emitted. Risks/study notes: a FIXME notes imperfect recovery when one TCB pair conflicts but another independent TCB should still warn.
