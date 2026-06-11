# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-collapse-clause.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-collapse-clause.cpp`
Purpose: deep semantic test for `collapse` loop-count checking and tight-nesting requirements. It covers too-large collapse counts, intervening non-for loops, extra sibling `for` loops, nested OpenACC directives inside intervening regions, `force:` relaxing tight-nesting, range-for cases, template instantiation notes, and missing terminating conditions on associated loops. Integration role: primary validator for loop association rules on combined constructs. Risks/study notes: this is one of the densest OpenACC Sema files; it exercises not just clause parsing but structural traversal of nested statements and the special “intervening code” model.
