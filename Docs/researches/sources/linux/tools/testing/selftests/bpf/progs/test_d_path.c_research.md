# Research: sources/linux/tools/testing/selftests/bpf/progs/test_d_path.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_d_path.c` is a BPF selftest source whose purpose is to exercise filesystem-facing helpers and LSM/tracing hooks from BPF programs. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@fentry/security_inode_getattr`, `BPF_PROG@fentry/filp_close`, `BPF_PROG@fentry/vfs_fallocate`; data types `struct path`, `struct kstat`, `struct file`; key macros/constants `MAX_PATH_LEN`, `MAX_FILES`. The program contexts covered are fentry trampoline context.

## Control Flow

Control enters through `BPF_PROG` attached at `fentry/security_inode_getattr`; `BPF_PROG` attached at `fentry/filp_close`; `BPF_PROG` attached at `fentry/vfs_fallocate`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_get_current_pid_tgid`, `bpf_d_path`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Helper availability and pointer provenance rules vary by program type. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `fentry/security_inode_getattr`, `fentry/filp_close`, `fentry/vfs_fallocate`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
