# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/relative_directory.json

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/relative_directory.json`
CDB verifying that scan-deps resolves relative paths against each command’s `directory`. One entry uses a file path relative to `DIR`, the other changes the working directory to `DIR/Inputs` and compiles `relative_directory_input2.cpp` with `-I.`.
