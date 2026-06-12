# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sig_in_xattr.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sig_in_xattr.c` is a BPF selftest source whose purpose is to exercise filesystem-facing helpers and LSM/tracing hooks from BPF programs. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@lsm.s/file_open`; data types `struct fsverity_digest`, `struct file`, `struct bpf_dynptr`, `struct bpf_key`; key macros/constants `SHA256_DIGEST_SIZE`, `MAX_SIG_SIZE`, `MAGIC_SIZE`, `SIZEOF_STRUCT_FSVERITY_DIGEST`. The program contexts covered are LSM hook context.

## Control Flow

Control enters through `BPF_PROG` attached at `lsm.s/file_open`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<errno.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`; local selftest headers `vmlinux.h`, `bpf_kfuncs.h`, `err.h`; BPF helpers `bpf_get_current_pid_tgid`, `bpf_dynptr_from_mem`, `bpf_get_fsverity_digest`, `bpf_get_file_xattr`, `bpf_lookup_user_key`, `bpf_verify_pkcs7_signature`, `bpf_key_put`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `lsm.s/file_open`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
