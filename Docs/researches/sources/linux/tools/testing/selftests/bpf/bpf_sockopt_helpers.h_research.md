# Research: sources/linux/tools/testing/selftests/bpf/bpf_sockopt_helpers.h

## Purpose
Provides a compact BPF sockopt helper program body for get/set socket priority tests.

## Important APIs/data structures
Defines `get_set_sk_priority(void *ctx)`, which treats context as `struct bpf_sockopt` and accesses `sk->sk_priority`.

## Control flow
The helper checks that `ctx->sk` is present, compares the current socket priority against `ctx->optval`, and returns `0` on match or `1` otherwise.

## Dependencies
Includes `<sys/socket.h>` and `<bpf/bpf_helpers.h>` and requires `struct bpf_sockopt`/socket context visibility from the BPF build.

## Integration points
Included by BPF sockopt selftests that share identical priority-check logic.

## Risks
Assumes `ctx->optval` points to an integer and that `ctx->sk` is accessible for the program type. Verifier constraints depend on the enclosing section and context declaration.

## Test/build signals
Tests using it should load and report expected pass/fail based on socket priority comparison.
