# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/subframework_header_dir_symlink_cdb.json

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/subframework_header_dir_symlink_cdb.json`
Two-entry CDB for subframework header-directory symlink behavior. It mixes `-iframework`, `-F`, macros, and path normalization through `frameworks_symlink/../frameworks_symlink` to catch canonicalization bugs.
