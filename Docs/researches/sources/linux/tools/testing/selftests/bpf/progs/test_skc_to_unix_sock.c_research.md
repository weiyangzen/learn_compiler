# Research: sources/linux/tools/testing/selftests/bpf/progs/test_skc_to_unix_sock.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_skc_to_unix_sock.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@fentry/unix_listen`; data types `struct socket`, `struct unix_sock`, `struct sockaddr_un`. The program contexts covered are fentry trampoline context.

## Control Flow

Control enters through `BPF_PROG` attached at `fentry/unix_listen`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`; local selftest headers `vmlinux.h`, `bpf_tracing_net.h`; BPF helpers `bpf_get_current_pid_tgid`, `bpf_skc_to_unix_sock`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `fentry/unix_listen`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
