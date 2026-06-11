# Research: sources/llvm-project/clang/include/clang/Tooling/ReplacementsYaml.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/ReplacementsYaml.h`
- YAML mapping traits for serializing/deserializing `Replacement` and `TranslationUnitReplacements`.
- Uses a normalization helper because `Replacement` exposes getters rather than mutable fields.
- Integration role: stable interchange format for tooling edits, reused by higher-level YAML diagnostics/change formats.
