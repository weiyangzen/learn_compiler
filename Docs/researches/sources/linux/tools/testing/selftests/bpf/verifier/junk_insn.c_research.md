# Research: sources/linux/tools/testing/selftests/bpf/verifier/junk_insn.c

## Purpose
This file verifies rejection of malformed or reserved BPF instruction encodings. It is a decoder-level negative test suite.

## Important APIs/Data Structures
The cases use `BPF_RAW_INSN` with opcode `0`, opcode `-1`/`0xff`, malformed `BPF_LDX | BPF_MEM | BPF_W`, and `0x7f`, followed by `BPF_EXIT_INSN`.

## Control Flow
Each test begins with a junk instruction and then exits. The verifier should reject while decoding or validating the first instruction, before runtime flow matters.

## Dependencies
The tests depend on the verifier instruction decoder and reserved-field validation logic.

## Integration Points
This file is a low-level guardrail for the verifier corpus. It prevents undefined instruction encodings from reaching deeper analysis paths.

## Risks
Diagnostic strings can change when decoder validation order changes. The behavioral requirement is rejection; exact wording is the brittle part.

## Test/Build Signals
Expected rejections include `unknown opcode 00`, `BPF_LDX uses reserved fields`, `unknown opcode ff`, and `BPF_ALU uses reserved fields`.
