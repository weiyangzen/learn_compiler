# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/data.c

Source group: `group-005081-a5c6a77d689e`
Grouped report: `Docs/researches/groups/group-005081-a5c6a77d689e_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/data.c`
- Purpose: broad syntax/lowering test for `#pragma acc data` with control/configuration clauses rather than copy semantics alone.
- Important symbols/configuration: `acc_data(int cond)`, `default(none|present)`, `async`, `if`, `wait`, `device_type(...)`, `deviceptr`, `present`, and `attach`.
- Coverage: checks conversion of host expressions into CIR/MLIR operand types, e.g. `!s32i -> si32` for async/wait queue IDs and `!s32i -> !cir.bool -> i1` for `if`; verifies multi-`device_type` clause expansion in emitted `acc.data` operands.
- Synchronization/path details: `wait` cases cover bare waits, typed waits, `devnum:` syntax, queue lists, and combined generic/device-specific waits; `async` cases cover default async, numeric async, and device-specific overrides.
- Data operand integration: `deviceptr`, `present`, and `attach` clauses are lowered into dedicated ACC ops before entering `acc.data`, with `present` cleaned up by `acc.delete` and `attach` by `acc.detach`; async/device_type propagate to both setup and teardown where relevant.
- Risks/study notes: this file is a matrix test of clause composition, so it is brittle to printer formatting and operand ordering; it is useful for studying how OpenACC clause precedence/merging appears in CIR, especially when generic and `device_type`-specific variants coexist.
