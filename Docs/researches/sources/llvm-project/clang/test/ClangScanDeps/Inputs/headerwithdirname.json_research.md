# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/headerwithdirname.json

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/headerwithdirname.json`
CDB for the “header named like a directory” test. It supplies both normal Clang and `clang-cl` invocations with `-I DIR`, `-I DIR/foodir`, and `-IInputs`, which is the crucial ambiguity the test resolves.
