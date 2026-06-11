# Research: sources/llvm-project/clang/test/Modules/Inputs/DebugCXX.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/DebugCXX.h`
Rich C++ debug-info fixture defining records, enums, templates, explicit instantiations, anonymous types, inheritance, and forward declarations inside/outside `DebugCXX`. Important symbols include `Struct`, `Enum`, `Template`, `Outer::Inner`, `Virtual`, `Template1`, `Specialized`, `WithSpecializedBase`. Risk/study: this header is the semantic backbone for several debug metadata tests.
