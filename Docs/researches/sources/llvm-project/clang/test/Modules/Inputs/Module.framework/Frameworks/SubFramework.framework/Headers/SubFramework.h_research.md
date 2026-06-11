# Research: sources/llvm-project/clang/test/Modules/Inputs/Module.framework/Frameworks/SubFramework.framework/Headers/SubFramework.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/Module.framework/Frameworks/SubFramework.framework/Headers/SubFramework.h`
Guarded subframework header defining private macro marker and `char *module_subframework;`. Role is subframework import plus macro-privacy fixture. Risk/study: global definition and `#__private_macro` are intentional.
