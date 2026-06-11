# Research: sources/llvm-project/clang/test/OpenMP/nvptx_declare_variant_name_mangling.cpp

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_declare_variant_name_mangling.cpp`
- Purpose: checks that NVPTX declare-variant definitions get unique mangled names rather than colliding with the base `bar()` / `baz()` symbols.
- Important symbols/configuration: base `bar`/`baz`, `begin declare variant` with `match(device={arch(nvptx,nvptx64)}, implementation={extension(match_any)})`, and `main()` target callsite.
- Dependencies/integration: FileCheck requires both original symbols and `$ompvariant$`-suffixed definitions/calls to exist, while explicitly forbidding calls to the base mangled names in selected device code.
- Risks/study notes: name mangling is ABI-sensitive, so this test is intentionally narrow and symbol-focused. Useful for understanding how Clang keeps variant bodies link-distinct while preserving overload identity.
