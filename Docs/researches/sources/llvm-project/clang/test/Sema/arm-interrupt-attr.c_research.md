# Research: sources/llvm-project/clang/test/Sema/arm-interrupt-attr.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-interrupt-attr.c`
Validator for `interrupt` on ARM. Without VFP it checks accepted string kinds, bad casing, non-string/extra args, and forbids direct calls to ISR functions; with VFP it emits the warning about clobbering floating-point state. Integration spans attribute parsing and call restrictions.
