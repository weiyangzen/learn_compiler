# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_tailcall_jit.c

## Purpose
This file verifies x86-64 JIT code generation for tail calls from a subprogram. It checks that the JIT preserves and passes the tail-call counter pointer correctly through the main program and a called subprogram that performs `bpf_tail_call`.

## Important APIs/Data Structures
It defines a `BPF_MAP_TYPE_PROG_ARRAY` `jmp_table` with entry zero pointing back to `main`. A static auxiliary naked subprogram `sub` loads the jump table, sets key zero, and calls helper number `12` (`bpf_tail_call`). The `main` tc program calls `sub` and exits. The file uses many `__jited` assertions under `__arch_x86_64`.

## Control Flow
At runtime, `main` calls `sub`; `sub` attempts to tail-call back to `main` through `jmp_table`. The asserted JIT text checks the prologue that establishes tail-call counter storage, preserves the counter pointer at stack slots, restores it before subprogram calls, and increments/checks the counter inside the tail-call implementation before jumping to the target.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h`. It depends specifically on x86-64 JIT disassembly formatting, x86 control-flow enforcement prefixes such as `endbr64`, and optional return thunk formatting.

## Integration Points
It integrates with BPF tc program loading, prog-array tail calls, subprogram call JIT lowering, and selftest JIT-disassembly matching. It is not a generic verifier test; it is an architecture-specific JIT regression test.

## Risks
The `__jited` expectations are highly brittle across x86-64 JIT prologue changes, retpoline/rethunk variants, and instruction padding changes. The semantic risk being protected is serious: losing the tail-call counter pointer across subprogram calls could break tail-call depth enforcement.

## Test/Build Signals
The expected signal is successful load on x86-64 with JIT text matching the annotated prologue, subprogram call, counter restore, counter compare/increment, and jump sequence. Non-x86-64 targets should ignore the x86-specific `__jited` checks.
