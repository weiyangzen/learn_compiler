# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/ctx_rewrite.c

## Purpose
Verifies verifier context-access rewrites by comparing translated BPF instructions against expected disassembly patterns for multiple program/context fields.

## Important APIs/data structures
`struct test_case` defines program type, attach type, context field offset/size, and read/write patterns. Uses BTF lookup, regex parsing, `bpf_prog_load`, `get_xlated_program`, `disasm_insn`, and pattern variables such as `$ctx`, `$src`, and field references.

## Control flow
`test_ctx_rewrite` compiles regexes, loads vmlinux BTF, and runs every case. Each case builds minimal LDX/STX/ST programs for a context field, loads them, retrieves translated instructions, disassembles them to text, and matches that text against BTF-resolved patterns.

## Dependencies
Requires vmlinux BTF, disassembly helpers, verifier context conversion support, and architecture-specific pattern compatibility.

## Integration points
Directly checks the contract between verifier `convert_ctx_access` rewrites and generated machine-independent BPF instruction text.

## Risks
Expected patterns are sensitive to verifier codegen and architecture-specific sign-extension differences.

## Test/build signals
Success is exact pattern match for every generated read/write program.
