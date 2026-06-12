# Research: sources/linux/tools/testing/selftests/bpf/verifier/atomic_and.c

## Purpose
`verifier/atomic_and.c` contributes verifier testcases for `BPF_ATOMIC_AND` semantics. The cases validate both fetch and non-fetch variants, 64-bit and 32-bit widths, and source-register edge cases.

## Important APIs/data structures
The file is a fragment included into the global `struct bpf_test tests[]` array through `verifier/tests.h`. Each entry defines `.descr`, `.insns`, and `.result = ACCEPT`. Instruction macros include `BPF_ST_MEM`, `BPF_MOV64_IMM`, `BPF_MOV32_IMM`, `BPF_ATOMIC_OP`, `BPF_LDX_MEM`, `BPF_JMP_IMM`, `BPF_JMP32_IMM`, and `BPF_EXIT_INSN`.

## Control flow
Each testcase stores an initial value on the stack, performs atomic AND, checks the memory result, checks fetch behavior when `BPF_FETCH` is set, and exits with nonzero values on failure. The no-fetch case confirms the source register is not clobbered. The fetch cases confirm the source register receives the old memory value and that `R0` is not accidentally clobbered by JIT lowering.

## Dependencies
It depends on the verifier runner's include environment for BPF instruction macros and result enums. It is not a standalone C translation unit.

## Integration points
`test_verifier.c` loads and optionally executes these cases as part of the verifier matrix. They specifically stress verifier acceptance and JIT/runtime semantics for atomic AND instructions.

## Risks
Because these are raw instruction fragments, register or stack mistakes can create verifier failures unrelated to the intended atomic behavior. Runtime checks rely on accepted socket-filter execution returning the programmed nonzero error codes. JIT-specific clobber checks may behave differently on architectures with distinct lowering.

## Test/build signals
The expected load result is `ACCEPT` for every case. Runtime success is exit return 0; nonzero returns identify failed semantic checks. Build success requires inclusion through the verifier testcase generator.
