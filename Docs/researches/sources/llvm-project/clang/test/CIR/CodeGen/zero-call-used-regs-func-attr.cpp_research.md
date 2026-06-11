# Research: sources/llvm-project/clang/test/CIR/CodeGen/zero-call-used-regs-func-attr.cpp

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/zero-call-used-regs-func-attr.cpp`
Purpose: checks propagation of `zero_call_used_regs` from command-line defaults and per-function attributes into CIR function metadata and LLVM attributes.

Important symbols/configuration: command-line variants `none/default`, `skip`, and `all-gpr`; functions `normal`, `skip`, `all`, `used`, `used_gpr_arg`, and call site coverage inside `caller()`. Key attribute spellings are `zero_call_used_regs = "..."` in CIR and `"zero-call-used-regs"="..."` in LLVM.

Dependencies/integration role: exercises Clang attribute parsing plus CIR/LLVM attribute emission. It also verifies call instructions inherit the callee’s attribute when appropriate.

Risks/study notes: intentionally tests metadata shape, not backend register-zeroing behavior. Interaction precedence between TU-wide flags and explicit attributes is the main semantics to watch.
