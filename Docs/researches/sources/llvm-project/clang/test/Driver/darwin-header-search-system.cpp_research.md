# Research: sources/llvm-project/clang/test/Driver/darwin-header-search-system.cpp

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-header-search-system.cpp`
Purpose: tests Darwin system include search outside C++ stdlib handling. Key options are `-resource-dir`, `-isysroot/--sysroot`, `-nobuiltininc`, `-nostdlibinc`, `-nostdinc`, and `-ibuiltininc`, with ordering/override semantics explicitly covered. Dependencies are fake sysroots and FileCheck. Role: protects cc1 builtin/resource/system include assembly; risk is exact flag ordering and subtle last-option-wins semantics. Study: useful map of which flags drop `usr/local`, resource headers, or `usr/include`.
