# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RuntimeLibcallUtil.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RuntimeLibcallUtil.h`
Declares helper lookup functions mapping opcodes/types/orderings to `Libcall` enum values. Important families are integer ops (`getSHL`/`MUL`/`DIV`...), FP conversions and math (`getFPEXT`, `getPOW`, `getSINCOS`...), outlined atomics helpers, and unordered-atomic memop lookups; dependencies include `EVT`/`MVT`, `RuntimeLibcalls.h`, ISD opcodes, and `AtomicOrdering`. Integration role: central table-driven bridge from codegen operations to runtime helper symbols. Risks/study notes: callers must handle `UNKNOWN_LIBCALL`, and atomic/libcall selection depends jointly on opcode, type width, and ordering, so mismatched inputs can silently disable lowering.
