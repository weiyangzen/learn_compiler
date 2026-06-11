# Research: sources/llvm-project/clang/test/Driver/mmapsyms.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/mmapsyms.c`
- Purpose: tests AArch64 alternative mapping symbol support exposed through `-Wa,-mmapsyms=...`.
- Important configuration: `implicit` should become `-mmapsyms=implicit` for `-cc1`/`-cc1as`; adding a later `default` disables it. LTO mode should translate to `-plugin-opt=-implicit-mapsyms`. Unsupported on Darwin arm64 and x86_64.
- Dependencies/integration: covers assembler-option parsing, target gating, and LTO plugin-option bridging.
- Risks/study notes: this is a driver/plumbing test, not an assembler semantic test. The “last one wins” behavior is important.
