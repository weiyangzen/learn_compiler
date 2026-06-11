# Research: sources/llvm-project/clang/lib/Lex/InitHeaderSearch.cpp

Source group: `group-004945-7cf63b13829a`
Grouped report: `Docs/researches/groups/group-004945-7cf63b13829a_research.md`

## `sources/llvm-project/clang/lib/Lex/InitHeaderSearch.cpp`
- Purpose: converts `HeaderSearchOptions` plus language/target defaults into the ordered `DirectoryLookup` set consumed by `HeaderSearch`.
- Important symbols/configuration: `InitHeaderSearch` accumulates `DirectoryLookupInfo` entries, supports sysroot remapping via `AddPath`, performs duplicate elimination in `RemoveDuplicates`, and finalizes ordering in `Realize`; public entry point is `ApplyHeaderSearchOptions`.
- Dependencies/integration: depends on `FileManager`, `HeaderSearch`, `HeaderMap`, target triple logic, and build-time `C_INCLUDE_DIRS`. It is the policy layer deciding user, angled, system, framework, and builtin include search order.
- Risks/study notes: default include logic is explicitly transitional and partly expected to move into the driver; duplicate removal intentionally prefers system directories over equivalent user directories to match GCC semantics; sysroot handling warns on poisoned `/usr/include`-style paths when cross-compiling.
