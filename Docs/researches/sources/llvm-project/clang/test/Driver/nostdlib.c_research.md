# Research: sources/llvm-project/clang/test/Driver/nostdlib.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/nostdlib.c`
- Purpose: broad regression coverage for `-nostdlib` and related argument-claiming behavior.
- Important configuration: no `--start-group`; on Linux and MSVC, `--rtlib=compiler-rt` becomes unused when `-nostdlib` is present; also ensures `-nostartfiles` and `-nostdlib` together do not produce unused-argument warnings.
- Dependencies/integration: link-line suppression policy across platforms.
- Risks/study notes: distinguishes unused-argument diagnostics from actual linker behavior.
