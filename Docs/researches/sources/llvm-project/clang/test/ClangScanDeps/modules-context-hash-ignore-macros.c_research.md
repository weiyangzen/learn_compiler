# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-ignore-macros.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-ignore-macros.c`
Verifies `-fmodules-ignore-macro=FOO` removes macro `FOO` from the module’s canonical command/hash while leaving it present in the TU command. Three TUs demonstrate plain, macro-defined, and ignored-macro cases producing two distinct module hashes.
