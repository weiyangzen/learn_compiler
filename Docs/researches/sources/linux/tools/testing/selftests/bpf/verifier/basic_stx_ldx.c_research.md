# Research: sources/linux/tools/testing/selftests/bpf/verifier/basic_stx_ldx.c

## Purpose
This file tests basic load/store register validation for `STX`, `ST`, and `LDX` memory instructions. It ensures invalid source or destination register numbers are rejected before memory access semantics are considered.

## Important APIs/Data Structures
The tests use `BPF_STX_MEM`, `BPF_ST_MEM`, `BPF_LDX_MEM`, and `BPF_EXIT_INSN`, with expected result metadata. Invalid register numbers include values outside the architectural register set such as `11`, `12`, `14`, and an encoded `-1`/`R15`.

## Control Flow
Each case emits one invalid memory instruction followed by an exit. The verifier should reject at instruction/register validation time, so the exit path is not semantically relevant.

## Dependencies
The file depends on the verifier instruction decoder's register-number validation and exact diagnostic strings for invalid register references.

## Integration Points
It is low-level guardrail coverage used by the broader verifier suite. Correct rejection here prevents later memory access paths from receiving impossible register identifiers.

## Risks
The tests are intentionally narrow. They do not validate stack bounds or pointer types; they validate only register field legality. Decoder refactoring could change the order or spelling of errors.

## Test/Build Signals
Each case should reject with an `R<num> is invalid` message matching the malformed register field.
