# Research: sources/llvm-project/clang/test/SemaCXX/vla-ext-diag.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/vla-ext-diag.cpp`
Purpose: diagnostic policy test for VLAs in GNU++ vs standard C++ modes, especially whether Clang suggests `static_assert` in C++11+. Important symbols are `func` and `old_style_static_assert`; configuration matrix toggles `-Wvla` and `-Wno-vla-extension-static-assert`. Integration role: warning text and note-selection logic. Study note: comments explain why C++98 and C++11 note wording differs due to ICE vs constant-expression rules.
