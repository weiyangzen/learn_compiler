# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/SimpleAPI.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/SimpleAPI.h`
Purpose: minimal header exporting `extern int otherFrameworkAPI;`. Integration role: extra public symbol surface for the framework. ABI note: this single global is enough to test symbol collection across multiple public headers.
