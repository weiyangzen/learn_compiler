# Research: sources/llvm-project/clang/test/Sema/warn-gnu-designators.c

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-gnu-designators.c`
- Purpose: confirms that GNU designator syntax is accepted without diagnostics when `-Wno-gnu-designator` is set.
- Important symbols/config: one aggregate initializer using both old-style `x:17` and range designator `.z [3 ... 5] = 7`; file-level `// expected-no-diagnostics`.
- Dependencies/integration: parser/Sema coverage for GNU initializer extensions.
- Risks/study notes: intentionally tiny regression test; valuable as a “warning suppression still works” guard rather than semantic depth.
