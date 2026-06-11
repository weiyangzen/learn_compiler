# Research: sources/llvm-project/clang/test/Modules/module-init-forcelly-loaded-module.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/module-init-forcelly-loaded-module.cpp`
Purpose/role: regression test against duplicate global initialization when two force-loaded modules share the same header-defined registration object. Important symbols/configuration: common header defines `FooBarRegisterer`, `RegisterOnce`, `CreateFooBar`, global `kNullArgumentFooBar`, and `RegisterFooBarImpl`; two modules `test` and `test2` both include it; final IR must call `RegisterFooBarImpl` only once. Dependencies/integration: explicit `-fmodule-file=%t/test.pcm` and `%t/test2.pcm`, no implicit builds. Risks/study notes: shared inline/global initialization across forced modules can easily double-run.
