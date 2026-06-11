# Research: sources/llvm-project/clang/test/Preprocessor/file_name_macro.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/file_name_macro.c`
Purpose: verifies `__FILE_NAME__` expands to basename, including in included headers and MS mixed-separator include paths. Important symbols/configuration: local lines `1:`/`2:`, included helper headers under `include-subdir`, `BADINC` diagnostic path. Dependencies: macro expansion and include spelling/path normalization. Integration role: important for reproducible diagnostics and basename-oriented logging macros. Risks: search-path normalization differs in MS compatibility mode. Study notes: distinguishes `__FILE_NAME__` from full `__FILE__`.
