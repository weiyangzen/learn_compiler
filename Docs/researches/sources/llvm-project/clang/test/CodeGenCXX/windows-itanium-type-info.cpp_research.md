# Research: sources/llvm-project/clang/test/CodeGenCXX/windows-itanium-type-info.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/windows-itanium-type-info.cpp`
Purpose: verify RTTI/typeinfo/vtable emission and import/export classification for dllexport/dllimport classes on Windows Itanium, including `-fno-rtti` EH-import fallback behavior. Important symbols are exported `__fundamental_type_info`, imported `base`, exported `derived`, throwing `base`, imported `gatekeeper`, and `zuul`. Dependencies are Windows Itanium RTTI emission, dll storage classes, and the interaction between RTTI disabling and EH-required typeinfo. Study note: the file shows that some typeinfo still materializes under `-fno-rtti` when EH needs it.
