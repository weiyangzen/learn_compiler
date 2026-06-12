# Research: sources/linux/arch/mips/kernel/probes-common.h

## Purpose
This header provides shared instruction-decoding helpers for MIPS probe implementations. Its main role is to identify whether an instruction has a branch delay slot, which is critical for kprobes-like instrumentation correctness.

## Important APIs/data structures
- `__insn_is_compact_branch(union mips_instruction insn)`: external compact-branch classifier declared here.
- `__insn_has_delay_slot(const union mips_instruction insn)`: inline decoder for classic delay-slot-producing instructions.
- `union mips_instruction`: architecture-defined decoded instruction view from `<asm/inst.h>`.

## Control flow
The inline helper switches on opcode format, then drills into function or `rt` subfields for special cases like `jr`, `jalr`, and `bcond` variants. It returns `1` for classic jumps, branches, and CP1 branch forms that consume a delay slot, and `0` otherwise.

## Dependencies
The file depends entirely on the instruction field layout and opcode constants from `<asm/inst.h>`. Optional Octeon-specific branch encodings are included under `CONFIG_CPU_CAVIUM_OCTEON`.

## Integration points
It is meant to be included by probe-related MIPS code that must decide whether instrumentation or emulation has to account for a following delay-slot instruction. The separation into a header keeps the helper inlinable across multiple probe users.

## Risks
Instruction-decoding bugs here would cause probes to relocate or single-step the wrong instruction stream. That is high-risk because the failure mode is often silent control-flow corruption rather than a clean fault.

## Test/build signals
Build signals are mostly compile-time: the opcode constants and union fields must stay consistent. Runtime validation would come from probe tests covering jump, branch, and Octeon-specific cases, though no tests are present in this header itself.
