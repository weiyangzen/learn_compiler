# Research: sources/llvm-project/clang/test/Driver/no-action.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/no-action.c`
- Purpose: verifies target-specific options become “unused during compilation” warnings when no compile/link action is selected.
- Important configuration: empty `-mcpu=` and `-march=` on AArch64 and x86_64 with `--verbose` and `-###`.
- Dependencies/integration: driver argument-claiming behavior.
- Risks/study notes: guards against spurious hard errors in no-action invocations.
