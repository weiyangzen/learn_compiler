# Research: sources/linux/tools/testing/selftests/bpf/verifier/jump.c

## Purpose
This file stresses general jump validation, branch pruning, pointer comparison policy, jump range checking, loop-like back edges, subprogram call target validation, and dead code elimination.

## Important APIs/Data Structures
The cases use `BPF_JMP_IMM`, `BPF_JMP_REG`, `BPF_RAW_INSN` pseudo-calls, stack stores, map deletion helper calls, `.fixup_map_hash_8b`, `.result_unpriv`, `.retval`, and SCHED_CLS metadata.

## Control Flow
Early jump tests compare context pointers or frame pointers against constants and write different stack slots along branches. Middle cases create long forward and backward jumps, including loops and unreachable exits. Later call/jump tests intentionally place calls or jumps across function boundaries, into invalid ranges, or before missing exits. The final dead-code elimination case relies on scalar deductions to avoid an unsafe register read.

## Dependencies
The file depends on verifier control-flow graph construction, jump offset validation, pointer comparison rules, stack state merging, map helper fixups, and subprogram target validation.

## Integration Points
This is broad branch-analysis coverage for the verifier. It interacts with unprivileged restrictions, stack tracking, map helper calls, and function-body isolation.

## Risks
Jump offset diagnostics are sensitive to instruction indexing. Pointer comparison policy differs between privileged and unprivileged modes, so expected results must preserve both tracks.

## Test/Build Signals
Passing signals include privileged acceptance of pointer comparison branch tests, unprivileged `R1 pointer comparison` rejections, `-ENOENT` return from map delete, explicit rejections such as `jump out of range from insn 1 to 4` and `last insn is not an exit or jmp`, and accepted dead-code elimination with return `2`.
