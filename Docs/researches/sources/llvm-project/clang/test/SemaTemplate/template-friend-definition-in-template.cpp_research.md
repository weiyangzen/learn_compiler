# Research: sources/llvm-project/clang/test/SemaTemplate/template-friend-definition-in-template.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/template-friend-definition-in-template.cpp`
Purpose: validates friend function-template definitions inside class templates and later use/explicit instantiation. Symbols are `foo1`, `foo2`, and templates `A`/`B` whose friend definitions return the enclosing non-type parameter `A1`. Study note: checks both ADL-usable injected friends and explicit instantiation of the friend template.
