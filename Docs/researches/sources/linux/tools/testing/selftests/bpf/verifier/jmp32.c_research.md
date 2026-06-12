# Research: sources/linux/tools/testing/selftests/bpf/verifier/jmp32.c

## Purpose
This file exhaustively tests 32-bit conditional jump semantics and verifier range deductions. It covers `JSET`, equality/inequality, unsigned comparisons, signed comparisons, immediate versus register operands, high-bit ignoring, and branch-derived packet bounds checks.

## Important APIs/Data Structures
The cases use `BPF_JMP32_IMM`, `BPF_JMP32_REG`, `BPF_DIRECT_PKT_R2`, `BPF_RAND_UEXT_R7`, `.runs`, `.retvals`, `.data64`, `.retval`, `.prog_type = BPF_PROG_TYPE_SCHED_CLS`, and `F_NEEDS_EFFICIENT_UNALIGNED_ACCESS`.

## Control Flow
Functional cases load packet data into `r7`, compare only the low 32 bits, and return `2` when expected branches are taken. Each jump family has immediate and register forms plus a min/max deduction case that uses verifier reasoning to prove otherwise unsafe reads unreachable. The final range-bound cases use 32-bit comparisons to validate packet bounds before direct packet reads.

## Dependencies
The file depends on packet direct-access setup, verifier scalar range analysis for 32-bit ALU/jump state, and unaligned packet access capability flags.

## Integration Points
It integrates branch semantics with verifier bounds propagation. The tests ensure low-32-bit comparisons do not accidentally use upper 64-bit data and that branch constraints feed memory safety analysis.

## Risks
The main risk is mixing signed and unsigned reasoning or leaking upper-bit state into `jmp32` decisions. Range deduction changes can affect acceptance of memory accesses even if branch execution results remain correct.

## Test/Build Signals
Expected signals include accepted SCHED_CLS programs, run matrices with precise `retval`/`data64` pairs, accepted min/max deduction tests, and successful direct packet reads after proven 32-bit bounds.
