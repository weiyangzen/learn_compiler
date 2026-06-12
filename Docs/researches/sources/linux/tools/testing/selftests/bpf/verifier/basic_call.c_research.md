# Research: sources/linux/tools/testing/selftests/bpf/verifier/basic_call.c

## Purpose
This file tests basic helper-call encoding validation and helper argument state handling. It rejects malformed call instructions, unknown helper IDs, and repeated helper calls where required context argument registers are not restored.

## Important APIs/Data Structures
The cases use `BPF_RAW_INSN` to hand-encode `BPF_CALL`, `BPF_FUNC_get_cgroup_classid`, `BPF_ALU64_REG`, `BPF_EXIT_INSN`, `.prog_type = BPF_PROG_TYPE_SCHED_CLS`, and expected verifier result metadata.

## Control Flow
The malformed call cases exit after an invalid call encoding and should be rejected during instruction validation. The argument-register negative case calls `get_cgroup_classid` twice without restoring `r1`; the positive case saves context in `r6`, calls once, restores `r1`, and calls again.

## Dependencies
The file depends on helper prototype checking for scheduler classifier programs and verifier reserved-field validation for raw call encodings.

## Integration Points
It links helper-call validation to caller-saved register semantics. Helper calls can clobber argument registers, so programs must restore context arguments before subsequent helper calls.

## Risks
The exact unknown-opcode and reserved-field diagnostics can vary if instruction decoder validation order changes.

## Test/Build Signals
Expected outcomes are rejections for `unknown opcode 8d`, `BPF_CALL uses reserved`, `invalid func unknown#1234567`, and `R1 !read_ok`, plus one accepted restored-argument case.
