# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_load_acquire.c

## Purpose
This file validates verifier support for BPF atomic load-acquire instructions. It covers legal load-acquire from stack memory for 8, 16, 32, and 64-bit widths and rejects unsupported source registers, non-memory pointers, misalignment, and forbidden pointer classes.

## Important APIs/Data Structures
The source uses `BPF_ATOMIC_OP(..., BPF_LOAD_ACQ, ...)` through raw instruction encodings, `SEC("socket")`, `SEC("xdp")`, `SEC("flow_dissector")`, and `SEC("sk_reuseport")`. It references context types such as `xdp_md`, flow dissector keys, and `bpf_sock` by offset. The fallback `dummy_test` is compiled when atomics or compiler/JIT support is unavailable.

## Control Flow
The successful programs initialize a stack slot, issue a load-acquire of a specific width, and return zero. Failure cases omit initialization, use a scalar as the source pointer, use a misaligned stack address, attempt load-acquire from context, packet, flow-key, and socket pointers, or encode an invalid register such as `R15`.

## Dependencies
The tests depend on Clang/JIT support for atomic load-acquire, target architecture feature guards, BPF raw instruction macros, and verifier logic that restricts atomic loads to supported writable memory classes.

## Integration Points
The file integrates with verifier selftests by annotating both privileged and unprivileged outcomes. It exercises several program types so the verifier's pointer-class rules are checked beyond ordinary stack access.

## Risks
Architecture and compiler feature guards can cause only the dummy path to build, reducing coverage. Diagnostic messages are exact enough that verifier wording changes can break the test even when behavior remains safe.

## Test/Build Signals
Passing signals include successful stack load-acquire programs with `__retval(0)` and failures such as `R2 !read_ok`, `R1 invalid mem access 'scalar'`, `misaligned stack access`, `BPF_ATOMIC loads from R1 ctx is not allowed`, and `R15 is invalid`.
