# Research: sources/linux/tools/testing/selftests/bpf/progs/test_set_remove_xattr.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_set_remove_xattr.c` is a BPF selftest source whose purpose is to exercise filesystem-facing helpers and LSM/tracing hooks from BPF programs. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@lsm.s/inode_getxattr`, `BPF_PROG@lsm.s/inode_setxattr`; data types `struct dentry`, `struct bpf_dynptr`, `struct mnt_idmap`. The program contexts covered are LSM hook context.

## Control Flow

Control enters through `BPF_PROG` attached at `lsm.s/inode_getxattr`; `BPF_PROG` attached at `lsm.s/inode_setxattr`. The entry points delegate to local helpers such as `name_match_foo` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<errno.h>`, `<bpf/bpf_tracing.h>`; local selftest headers `vmlinux.h`, `bpf_kfuncs.h`, `bpf_misc.h`; BPF helpers `bpf_probe_read_kernel`, `bpf_strncmp`, `bpf_get_current_pid_tgid`, `bpf_dynptr_from_mem`, `bpf_get_dentry_xattr`, `bpf_set_dentry_xattr`, `bpf_remove_dentry_xattr`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Helper availability and pointer provenance rules vary by program type. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `lsm.s/inode_getxattr`, `lsm.s/inode_setxattr`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
