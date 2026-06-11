# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/target-filename-cdb.json

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/target-filename-cdb.json`
Large CDB matrix covering many `-o`, `-oX`, `/o`, and `/Fo` spellings for Clang and `clang-cl`. Its integration role is to verify how scan-deps infers target filenames from driver-style output arguments, including repeated outputs where the last spelling should win.
