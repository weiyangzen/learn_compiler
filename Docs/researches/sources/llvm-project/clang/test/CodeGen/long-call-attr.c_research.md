# Research: sources/llvm-project/clang/test/CodeGen/long-call-attr.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/long-call-attr.c`
Purpose: verifies MIPS CodeGen for call-distance attributes. It checks that GNU spellings `long_call/short_call` and aliases `far/near` become LLVM function attributes `"long-call"` and `"short-call"` on both declarations and definitions (`foo1`..`foo4`). Integration role: this is a frontend-to-IR attribute propagation test, not a behavioral runtime test. Risks/study notes: small but important for ABI/code-model correctness on MIPS, where attribute loss would silently change call sequence selection.
