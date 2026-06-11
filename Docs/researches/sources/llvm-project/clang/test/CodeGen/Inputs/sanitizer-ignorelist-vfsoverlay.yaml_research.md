# Research: sources/llvm-project/clang/test/CodeGen/Inputs/sanitizer-ignorelist-vfsoverlay.yaml

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/Inputs/sanitizer-ignorelist-vfsoverlay.yaml`
- Purpose: VFS overlay fixture for sanitizer ignorelist tests, modeling one valid virtual file and one broken mapping.
- Important symbols/integration: YAML fields `version`, `roots`, `external-contents`, and placeholders `@DIR@`, `@REAL_FILE@`, `@NONEXISTENT_FILE@`. Risk: parser/overlay tests depend on exact structure and quoting; this is tooling configuration, not C/C++ code.
