# Research: sources/llvm-project/clang/test/SemaCXX/warn-deprecated-specializations-in-system-headers.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-deprecated-specializations-in-system-headers.cpp`
Purpose: tests deprecation warnings for explicit template specializations declared in system headers, ensuring user-side instantiation warns while system-header internal use does not. Important symbols are `traits<T>`, deprecated `traits<int>`, `basic_string`, `should_not_warn`, and the self-inclusion header trick. Integration role: deprecation diagnostics with system-header suppression rules. Study note: default template arguments are the trigger point for the warning here.
