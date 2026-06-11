# Research: sources/llvm-project/clang/test/Sema/align-systemz.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/align-systemz.c`
ABI vs preferred-alignment regression for SystemZ globals. It asserts `__alignof__` on `char` and a one-byte struct remains `1` even though the target may prefer greater global alignment. Integration role is distinguishing semantic ABI alignment from backend placement preferences.
