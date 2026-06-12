# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/kptr_xchg_inline.c

## Purpose
Verifies that inline use of `bpf_kptr_xchg` is compiled into the expected instruction sequence.

## Important APIs/Data Structures
Uses `kptr_xchg_inline.skel.h`, `linux/filter.h`, `struct bpf_insn`, `bpf_program__fd`, and the `bpf_kptr_xchg` helper. The host inspects loaded program instructions rather than only executing the program.

## Control Flow
The test opens and loads the skeleton, obtains the program FD, reads program instructions, checks that enough instructions are present, and compares selected instruction slots with expected move and exchange encodings.

## Dependencies
Depends on generated BPF bytecode shape, kernel support for kptr exchange, and instruction retrieval through the test framework. The check is tightly coupled to compiler output.

## Integration Points
Acts as a low-level code-generation regression in the BPF prog_tests suite, validating helper inlining and instruction layout after libbpf load.

## Risks
Legitimate compiler or verifier codegen changes can require expected instruction updates. The test is intentionally brittle because it is checking emitted instructions, not just behavior.

## Test/Build Signals
Passing requires skeleton open/load success, successful instruction retrieval, instruction count greater than five, and bytewise equality for the expected move and kptr exchange instructions.
