# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules_cdb.json

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules_cdb.json`
Primary multi-entry compile database for module-scanning output tests under the normal Clang driver. It mixes multiple commands for the same TU, optional `-D INCLUDE_HEADER2`, varying `-o`, and implicit-module flags to verify deduping and context-hash-sensitive module emission.
