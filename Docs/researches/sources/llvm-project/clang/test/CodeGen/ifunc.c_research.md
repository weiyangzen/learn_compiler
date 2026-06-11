# Research: sources/llvm-project/clang/test/CodeGen/ifunc.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/ifunc.c`
Purpose: native ifunc lowering test across ELF, Mach-O-style targets that still accept the syntax, AVR addrspace(1), and sanitizer modes. Symbols mirror the Windows file: `foo`, `foo_ifunc`, `goo`, `goo_ifunc`, `hoo`, `hoo_ifunc`, `bar`, `bar2`, and `global`. Dependencies are `ifunc` IR emission, target-specific pointer address spaces, and `disable_sanitizer_instrumentation` on resolver functions. Integration role is symbol/ABI correctness plus sanitizer hygiene for resolvers.
