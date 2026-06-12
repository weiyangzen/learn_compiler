# Research: sources/linux/tools/testing/selftests/bpf/progs/test_probe_user.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_probe_user.c` is a BPF selftest source whose purpose is to exercise probe-read helper behavior for user memory and strings. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_KSYSCALL@ksyscall/connect`, `BPF_KSYSCALL@ksyscall/socketcall`; data types `struct test_pro_bss`, `struct sockaddr_in`; key macros/constants `SYS_CONNECT`. The program contexts covered are traffic-control classifier/action context.

## Control Flow

Control enters through `BPF_KSYSCALL` attached at `ksyscall/connect`; `BPF_KSYSCALL` attached at `ksyscall/socketcall`. The entry points delegate to local helpers such as `handle_sys_connect_common` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`; local selftest headers `vmlinux.h`, `bpf_misc.h`; BPF helpers `bpf_get_current_pid_tgid`, `bpf_probe_read_user`, `bpf_probe_write_user`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Helper availability and pointer provenance rules vary by program type. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `ksyscall/connect`, `ksyscall/socketcall`; CO-RE/BTF relocations resolving to the expected booleans, sizes, or field offsets; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
