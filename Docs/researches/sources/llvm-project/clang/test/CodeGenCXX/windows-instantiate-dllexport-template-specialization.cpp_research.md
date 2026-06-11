# Research: sources/llvm-project/clang/test/CodeGenCXX/windows-instantiate-dllexport-template-specialization.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/windows-instantiate-dllexport-template-specialization.cpp`
Purpose: verify that an explicitly specialized and `dllexport`ed member function template is instantiated/exported when used through another template. Important symbols are `s::f<true>()`, `template_using_f`, `use_template_using_f`, and the specialized exported definition. Dependencies are Windows dllexport semantics plus member-function-template instantiation. Study note: the file is small but checks a common trap: specialization visibility must survive template use sites.
