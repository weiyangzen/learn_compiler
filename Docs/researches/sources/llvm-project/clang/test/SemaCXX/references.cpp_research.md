# Research: sources/llvm-project/clang/test/SemaCXX/references.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/references.cpp`
Wide coverage for reference declarations, binding rules, cv/ref collapsing, arrays/functions as references, reference members, vector element binding, self-reference initialization, and template corner cases across language modes. Key symbols include `test3`–`test10`, `RefCollapseTypePrinting::*`, and many expected errors on invalid bindings and duplicate type aliases. Integration role is baseline Sema for references; study note is that this file mixes normative rules with historical crash/regression tests, so it is useful as a survey.
