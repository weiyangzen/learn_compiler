# Research: sources/llvm-project/clang/test/Driver/msvc_forward.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/msvc_forward.c`
- Purpose: checks library-name forwarding on Windows targets.
- Important configuration: `-loldnames -lkernel32.lib -luser32.lib` should normalize to `oldnames.lib`, `kernel32.lib`, `user32.lib` without doubling `.lib`.
- Dependencies/integration: linker argument canonicalization.
- Risks/study notes: avoids a common Windows-specific name mangling pitfall.
