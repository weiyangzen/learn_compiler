# Research: sources/linux/tools/testing/selftests/bpf/verifier/wide_access.c

## Purpose
This verifier fixture tests 64-bit loads and stores against selected `struct bpf_sock_addr` fields. It verifies that wide accesses are accepted only when the context offset and architecture alignment rules allow them.

## Important APIs/data structures
- Macros `BPF_SOCK_ADDR_STORE` and `BPF_SOCK_ADDR_LOAD` generate related descriptor entries.
- Uses `offsetof(struct bpf_sock_addr, field[off])` to target `user_ip6` and `msg_src_ip6` elements.
- Descriptors set `BPF_PROG_TYPE_CGROUP_SOCK_ADDR`, `BPF_CGROUP_UDP6_SENDMSG`, expected `ACCEPT`/`REJECT`, optional error strings, and `F_NEEDS_EFFICIENT_UNALIGNED_ACCESS`.

## Control flow
Each generated program performs a single 64-bit context access and exits. The verifier harness loads it and checks whether the access is accepted. The cases cover aligned and unaligned offsets for both load and store paths.

## Dependencies
This file depends on the verifier's context-access table for `bpf_sock_addr`, target architecture unaligned-access capability flags, and the cgroup socket-address program test harness.

## Integration points
It integrates with verifier context-access validation, especially field-size, offset, and alignment checks. It also provides regression coverage for IPv6 address fields that are laid out differently in the context.

## Risks
- Expected outcomes can vary with architecture support for efficient unaligned accesses, so flags must match harness/platform semantics.
- Error strings contain exact offsets and sizes; struct layout or verifier diagnostic changes can invalidate them.
- Macro-generated tests are compact but can hide which individual descriptor failed unless names remain clear.

## Test/build signals
Build signal is successful expansion in the verifier test suite. Runtime signal is that aligned `user_ip6` and `msg_src_ip6[1]` wide accesses pass while the documented unaligned/out-of-range accesses fail with matching verifier diagnostics.
