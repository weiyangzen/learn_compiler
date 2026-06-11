# Research: sources/llvm-project/clang/tools/CMakeLists.txt

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/tools/CMakeLists.txt`
- Purpose: top-level tool build manifest for Clang executables.
- Important symbols/configuration: conditionally adds CIR tools, `clang-repl`, analyzer tools, test tools, `clang-shlib`, `libclang`, and external `clang-tools-extra`.
- Dependencies/integration: ties feature flags like `CLANG_ENABLE_CIR`, `CLANG_INCLUDE_TESTS`, `HAVE_CLANG_REPL_SUPPORT`, `CLANG_ENABLE_STATIC_ANALYZER`, and platform/shared-library conditions to actual subdirectory inclusion.
- ABI/binary-tooling relevance: shared-library gating for `clang-shlib` is explicitly platform/export-count sensitive; analyzer/test tool presence affects lit substitutions.
- Risks/study notes: this is the build graph entry for the provided tool subset; conditional inclusion explains why test configs must probe tool existence.
