# Research: sources/llvm-project/clang/test/Driver/no-canonical-prefixes.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/no-canonical-prefixes.c`
- Purpose: tests `-no-canonical-prefixes` vs `-canonical-prefixes` using symlinked `clang`.
- Important configuration: canonical mode resolves InstalledDir and executable path to the real binary; non-canonical mode preserves `.` and `test-clang`.
- Dependencies/integration: depends on symlink behavior; unsupported on Windows.
- Risks/study notes: option precedence is explicitly tested with alternating flags.
