# Research: sources/llvm-project/clang/test/Driver/msvc-compiler-rt.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/msvc-compiler-rt.c`
- Purpose: tests runtime-library selection on MSVC targets.
- Important configuration: `--rtlib=compiler-rt` should link Clang builtins; `--rtlib=platform` suppresses them; `--rtlib=libgcc` is rejected.
- Dependencies/integration: Windows/MSVC-specific runtime policy in the driver.
- Risks/study notes: confirms that MSVC platform does not accept GNU libgcc fallback.
