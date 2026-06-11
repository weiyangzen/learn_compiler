# Research: sources/llvm-project/clang/test/Index/skipped-bodies-templates.cpp

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/skipped-bodies-templates.cpp`
Purpose: verify skipped-body mode distinguishes inline templates with visible definitions from declarations without definitions. Important symbols are member templates `Foo<T>::with_body/without_body` and free templates `with_body<T>/without_body<T>`; `CHECK` expects warnings only for the undefined inline declarations. Study note: this is a precise test of template definition visibility when bodies are omitted.
