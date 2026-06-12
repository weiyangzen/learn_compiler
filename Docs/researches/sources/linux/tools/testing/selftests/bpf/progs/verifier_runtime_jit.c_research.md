# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_runtime_jit.c

## Purpose
This file is a BPF verifier/runtime selftest suite for JIT tail-call behavior in socket programs. It verifies that `bpf_tail_call` honors program-array bounds, missing entries, negative and wide indexes, branch-selected keys, recursive tail-call limits, and privileged versus unprivileged treatment of map pointer selection.

## Important APIs/Data Structures
Two `BPF_MAP_TYPE_PROG_ARRAY` maps, `map_prog1_socket` and `map_prog2_socket`, hold auxiliary socket programs. The maps are initialized with `dummy_prog_42_socket`, `dummy_prog_24_socket`, `dummy_prog_loop1_socket`, and `dummy_prog_loop2_socket`. Test programs are marked with `SEC("socket")`, `__description`, `__success`, `__success_unpriv`, `__failure_unpriv`, `__retval`, and `__retval_unpriv`.

## Control Flow
Auxiliary programs either return fixed values or perform another tail call and then fall back to `41`. Main tests place the target map in `r2`, a key in `r3`, call `bpf_tail_call`, and then return a fallback value if no tail call occurs. Branching tests write and read `__sk_buff.cb[0]` to force branch selection before calling the helper. Different-map tests merge branches with distinct program-array pointers to exercise map-pointer abuse detection for unprivileged loads.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h` for section macros, verifier annotations, inline-assembly operand helpers, and unprivileged/JIT expectations. It also depends on the selftest loader's support for pre-populating prog-array map values with auxiliary BPF programs.

## Integration Points
It integrates with the BPF selftest verifier harness through annotated ELF sections and expected return values. Runtime behavior requires actual program-array tail calls, so these tests cover both verifier acceptance and generated JIT/interpreter execution semantics.

## Risks
The branch-sensitive tests are brittle if verifier state merging or unprivileged hardening changes its map-pointer rules. The `>32bit` key case has a separate unprivileged return expectation because verifier rewriting may skip the tail call. Tail-call loop tests rely on kernel tail-call depth handling and could expose architecture-specific JIT differences.

## Test/Build Signals
Passing signals are verifier load success for most programs, specific unprivileged rejection text for different-map pointer abuse, and exact runtime return values such as `42`, `24`, `41`, `1`, and `2`. The file builds as part of BPF selftest programs and ends with a GPL license section for helper availability.
