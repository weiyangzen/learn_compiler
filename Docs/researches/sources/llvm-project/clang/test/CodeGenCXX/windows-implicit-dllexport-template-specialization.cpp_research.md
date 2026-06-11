# Research: sources/llvm-project/clang/test/CodeGenCXX/windows-implicit-dllexport-template-specialization.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/windows-implicit-dllexport-template-specialization.cpp`
Purpose: ensure explicit `dllexport` of a template specialization also exports synthesized special member operations for dependent bases. Important symbols are `s<T>`, `t<T_> : s<T_>`, `extern template class t<char>`, and explicit `__declspec(dllexport)` instantiation. Dependencies are Windows dllexport semantics across MS and Itanium mangling modes. Study note: the checked exports are assignment operators for both the derived specialization and its base specialization.
