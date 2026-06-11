# Research: sources/llvm-project/clang/test/Sema/warn-documentation-crlf.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-documentation-crlf.c`
- Purpose: regression that documentation diagnostics do not crash on CRLF-terminated files.
- Important symbols: a `@param` comment attached to `nocrash1`.
- Dependencies/integration: intentionally lacks `-verify`; comment notes that the issue was in diagnostic printing.
- Risks/study notes: preserve DOS line endings if editing; content itself is secondary to newline handling.
