# Research: sources/linux/tools/perf/util/annotate-arch/annotate-riscv64.c

## Purpose
This file registers RISC-V instruction operation classification for perf annotate. It maps common RISC-V call, return, and branch/jump mnemonics into the shared annotation operation model.

## Important APIs/data structures
`arch__new_riscv64()` allocates a `struct arch` named `riscv`, sets the ELF id, comment character, and instruction association callback. `riscv64__associate_ins_ops()` maps mnemonic prefixes to generic `call_ops`, `ret_ops`, and `jump_ops`.

## Control flow
The association callback classifies `jal`, `jr`, and `call` prefixes as calls, `ret` as return, and any mnemonic beginning with `j` or `b` as jump. It caches matches through `arch__associate_ins_ops()` and returns NULL for all other names.

## Dependencies
The implementation uses `../disasm.h` for the architecture and instruction operation interfaces, plus `string.h`, `linux/compiler.h`, and `linux/zalloc.h`.

## Integration points
The file is used by the perf architecture registry via `arch__new_riscv64()`. Its classifications drive generic call/return/jump formatting, jump-source accounting, and local jump handling in annotate output.

## Risks
`jr` is classified as a call even though RISC-V `jr` is an indirect jump and may represent returns or tail calls depending on the register; this broad classification can skew call rendering. Prefix checks can classify longer unrelated mnemonics if they begin with the same characters. No target parser is provided beyond the generic disassembly path.

## Test/build signals
Build coverage comes from perf compilation. Runtime tests should annotate RISC-V code containing `jal`, `call`, `ret`, conditional branches, unconditional jumps, and `jr` cases to confirm whether the broad classification matches expected UI behavior.
