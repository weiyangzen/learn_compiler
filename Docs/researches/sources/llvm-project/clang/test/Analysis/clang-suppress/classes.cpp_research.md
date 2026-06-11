# Research: sources/llvm-project/clang/test/Analysis/clang-suppress/classes.cpp

Source group: `group-005037-9ce4c615527d`
Grouped report: `Docs/researches/groups/group-005037-9ce4c615527d_research.md`

## `sources/llvm-project/clang/test/Analysis/clang-suppress/classes.cpp`
Purpose: non-template coverage for `[[clang::suppress]]` on classes and methods. Important cases are inline method suppression via suppressed class, failure of suppression when only the in-class declaration is annotated but the out-of-line definition is not, and a template member function whose instantiation precedes its definition. Integration role: validates suppression lookup through lexical/instantiation contexts. Risks/study notes: `Clazz::templated_memfn` is a targeted regression for early instantiation finding the right declaration context.
