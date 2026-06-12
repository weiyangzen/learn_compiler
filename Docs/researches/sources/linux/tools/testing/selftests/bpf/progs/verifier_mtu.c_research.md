# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_mtu.c

## Purpose
This small fixture tests `bpf_check_mtu` interaction with an uninitialized stack output parameter. It distinguishes privileged verifier acceptance from unprivileged stack-read rejection.

## Important APIs/Data Structures
The program is `SEC("tc/ingress")` and takes `struct __sk_buff *ctx`. It declares an uninitialized `__u32 mtu`, passes `&mtu` to `bpf_check_mtu`, and returns `TCX_PASS`. Annotations include `__caps_unpriv(CAP_BPF|CAP_NET_ADMIN)` and an unprivileged failure message.

## Control Flow
The control flow is straight-line C: create a local stack slot, call `bpf_check_mtu(ctx, 0, &mtu, 0, 0)`, and return. The test is about helper argument validation and stack initialization, not runtime MTU value.

## Dependencies
It depends on `vmlinux.h` for `struct __sk_buff`, helper prototype availability, TCX return constants, and verifier privilege policy for stack reads passed to helpers.

## Integration Points
The file integrates with TC ingress selftest loading. It is a concise regression test for unprivileged stack initialization handling around helper out-parameters.

## Risks
Helper semantics or unprivileged capability requirements can change the expected outcome. Because the program ignores the helper return value and output, compiler optimization must still preserve the helper call for the test to be meaningful.

## Test/Build Signals
Privileged load should succeed. Unprivileged load under the annotated caps should fail with `invalid read from stack`.
