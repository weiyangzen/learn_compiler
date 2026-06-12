# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_gotox.c

## Purpose
This file tests computed jump-table support for `BPF_JA | BPF_X` (`gotox`). It validates legal jump-table construction and rejects malformed encodings, bad destination registers, invalid memory ranges, writable tables, cross-subprogram jumps, and non-unique table entries.

## Important APIs/Data Structures
The source uses raw instruction macros such as `BPF_RAW_INSN` and helper macros that define simple jump-table programs. Jump tables are modeled as inline data accessed through a register used by the computed jump instruction.

## Control Flow
Valid tests construct a table, bound the index, issue a computed jump, and return from one of the target blocks. Invalid tests deliberately use reserved fields, omit the table, pass a non-table pointer, misalign access, make table memory invalid or writable, or place targets outside the owning subprogram.

## Dependencies
It depends on CPU v4 BPF instruction support, verifier jump-table analysis, raw instruction definitions from BPF headers, and `bpf_misc.h`. No external maps or helpers are used.

## Integration Points
The verifier harness matches success return values and failure messages such as reserved-field misuse or invalid memory access. These programs integrate directly with instruction decoder and control-flow graph validation.

## Risks
Computed jumps are security-sensitive because verifier reachability and subprogram boundaries must remain sound. Any change to instruction encoding checks or jump-table memory classification can affect many cases.

## Test/Build Signals
Expected signals include accepted legal computed jumps and rejected malformed or unsafe jump tables. A successful run demonstrates that computed jumps remain bounded, read-only, aligned, and local to the proper function.
