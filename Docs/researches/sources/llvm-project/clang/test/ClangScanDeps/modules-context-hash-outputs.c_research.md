# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-outputs.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-outputs.c`
Tests that secondary outputs like dependency files affect module context hashes. TU `tu1.c` uses `-MD -MF`, `tu2.c` does not; the scanner should therefore produce two `Mod` variants with distinct canonical module commands.
