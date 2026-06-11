# Research: sources/llvm-project/clang/test/CodeGen/cfi-icall-cross-dso.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-cross-dso.c`
- Purpose: tests cross-DSO indirect-call CFI for both Itanium and MSVC mangling schemes, including diagnostic and trap paths.
- Important symbols/configuration: `-O1 -fno-inline -fsanitize=cfi-icall -fsanitize-cfi-cross-dso -fsanitize-cfi-canonical-jump-tables`; separate runs for Linux and Windows, with and without trap mode.
- Dependencies/integration: checks `llvm.type.test` metadata strings/hashes, `__cfi_slowpath` vs `__cfi_slowpath_diag`, emitted source/type diagnostic globals, function `!type` metadata on definitions, and module flag `!"Cross-DSO CFI"`.
- Risks/study notes: the important comparison is mangling-dependent type identity (`_ZTS...` vs `?6AX...`) and how declarations like `h()` do not get extra type entries while address-returning helpers `g1`/`h1` preserve the ABI metadata.
