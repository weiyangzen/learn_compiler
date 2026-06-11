# Research: sources/llvm-project/clang/test/Modules/objc-categories.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/objc-categories.cpp`
Purpose/role: verifies Objective-C category blocks are serialized only in Objective-C module builds, not C++-only builds. Important symbols/configuration: build `%S/Inputs/module.modulemap` once as `cxx_library` in C++, once as `category_top` in Objective-C, then inspect PCM with `llvm-bcanalyzer` for `OBJC_CATEGORIES` and `OBJC_CATEGORIES_MAP`. Dependencies/integration: bitcode-level PCM structure check. Risks/study notes: ABI/binary-tooling relevant because it inspects serialized block kinds directly.
