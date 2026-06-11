# Research: sources/llvm-project/clang/test/CIR/CodeGen/cleanup-conditional-eh.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-conditional-eh.cpp`
- Purpose: exception-enabled version of conditional-cleanup tests for ternaries producing temporaries and nested full-expression cleanup scopes.
- Important symbols/config: `S`, `A`, `B`, `T`; functions `test_ternary_temporary`, `test_ternary_both_branches`, `test_return_ternary`, `test_false_positive_conditional`, `test_nested_ewc`.
- Dependencies/integration: validates CIR `cleanup all` plus per-branch cleanup flags, and LLVM/OGCG unwind CFG differences when constructors or method calls can throw.
- Risks/study notes: main topic is conditional destructor activation under EH. The comments explicitly distinguish CIR->LLVM and OGCG structural choices, making this a good comparative study file.
