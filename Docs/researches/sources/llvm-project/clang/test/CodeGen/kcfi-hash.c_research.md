# Research: sources/llvm-project/clang/test/CodeGen/kcfi-hash.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/kcfi-hash.c`
Purpose: verifies selectable hash algorithm metadata for KCFI. `foo` exists only to force a module, and checks assert default/explicit `xxHash64` versus `FNV-1a` metadata strings. Dependency is KCFI plus `-fsanitize-kcfi-hash=...`. Integration role: option-to-metadata plumbing. Risk is small but cross-tooling relevant if downstream expects a particular hash kind.
