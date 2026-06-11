# Research: sources/llvm-project/clang/test/Preprocessor/file_test.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/file_test.c`
Purpose: tests `__FILE__`/`__BASE_FILE__` rewriting under `-ffile-prefix-map`, `-fmacro-prefix-map`, reproducible vs non-reproducible modes, and path canonicalization. Important symbols/configuration: multiple check prefixes for POSIX/Windows targets, included header through `./Inputs/./...`. Dependencies: source-manager file path canonicalization and prefix mapping. Integration role: critical for reproducible builds and path remapping. Risks: platform path-separator and canonicalization rules are subtle. Study notes: comments document expected removal of `./` and target-specific path rendering.
