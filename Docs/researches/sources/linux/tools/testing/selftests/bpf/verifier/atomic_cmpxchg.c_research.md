# Research: sources/linux/tools/testing/selftests/bpf/verifier/atomic_cmpxchg.c

## Purpose
This verifier selftest file covers `BPF_CMPXCHG` atomic compare-and-exchange semantics for stack memory. It validates 64-bit and 32-bit compare/exchange behavior, source register initialization, 32-bit zero-extension of the returned old value, and verifier treatment of pointer values that flow through `r0`, the implicit comparison/result register for cmpxchg.

## Important APIs/Data Structures
The file is a set of verifier test-case initializers using `BPF_ST_MEM`, `BPF_STX_MEM`, `BPF_LDX_MEM`, `BPF_MOV32_*`, `BPF_MOV64_*`, `BPF_JMP*`, `BPF_EXIT_INSN`, and `BPF_ATOMIC_OP(..., BPF_CMPXCHG, ...)`. Test metadata uses `.result`, `.result_unpriv`, `.errstr`, `.errstr_unpriv`, and `.flags`.

## Control Flow
The smoke tests initialize a stack slot, attempt a failed cmpxchg, check the returned old value and unchanged memory, then attempt a successful cmpxchg and check the replacement. Later cases deliberately place pointers or partial pointer copies in `r0` and run cmpxchg to exercise privileged versus unprivileged pointer-leak checks.

## Dependencies
The cases depend on the verifier harness definitions for atomic instruction macros, expected result constants, unprivileged result matching, and alignment feature flags.

## Integration Points
This file integrates with the BPF verifier test runner as one include-style fragment in the verifier corpus. It specifically exercises verifier atomic typing, stack slot tracking, pointer leak rules, and JIT/runtime behavior for cmpxchg return registers.

## Risks
The highest-risk behavior is conflating 32-bit scalar returns with full-width pointer/scalar state. Changes to cmpxchg register conventions, pointer leakage policy, or stack slot precision can make these expected errors stale.

## Test/Build Signals
Passing signals include accepted 32-bit/64-bit smoke tests and precise rejection strings such as `!read_ok`, `invalid size of register fill`, `R0 leaks addr into mem`, `R10 partial copy of pointer`, and `R0 invalid mem access`.
