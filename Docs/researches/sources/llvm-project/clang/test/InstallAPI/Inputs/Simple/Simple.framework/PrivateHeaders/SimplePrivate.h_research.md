# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/PrivateHeaders/SimplePrivate.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/PrivateHeaders/SimplePrivate.h`
Purpose: private-header counterpart to public global declarations. It exports `privateGlobalVariable` and weak `weakPrivateGlobalVariable`, letting InstallAPI distinguish private SPI from public API while still tracking weak linkage. Study note: linkage attributes matter here even though the syntax is simple.
