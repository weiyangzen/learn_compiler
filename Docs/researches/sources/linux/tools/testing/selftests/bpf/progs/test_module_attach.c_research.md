# Research: sources/linux/tools/testing/selftests/bpf/progs/test_module_attach.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_module_attach.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@?raw_tp/bpf_testmod_test_read`, `BPF_PROG@?raw_tp/bpf_testmod_test_write_bare_tp`, `BPF_PROG@?raw_tp.w/bpf_testmod_test_writable_bare_tp`, `BPF_PROG@?tp_btf/bpf_testmod_test_read`, `BPF_PROG@?fentry/bpf_testmod_test_read`, `BPF_PROG@?fentry`, `BPF_PROG@?fentry/bpf_testmod:bpf_testmod_test_read`, `BPF_PROG@?fexit/bpf_testmod_test_read`, `BPF_PROG@?fexit/bpf_testmod_return_ptr`, `BPF_PROG@?fmod_ret/bpf_testmod_test_read`, and 1 more; data types `struct task_struct`, `struct bpf_testmod_test_read_ctx`, `struct bpf_testmod_test_write_ctx`, `struct bpf_testmod_test_writable_ctx`, `struct file`, `struct kobject`, `struct bin_attribute`. The program contexts covered are BTF tracepoint context, fentry trampoline context, fexit trampoline context, kprobe context.

## Control Flow

Control enters through `BPF_PROG` attached at `?raw_tp/bpf_testmod_test_read`; `BPF_PROG` attached at `?raw_tp/bpf_testmod_test_write_bare_tp`; `BPF_PROG` attached at `?raw_tp.w/bpf_testmod_test_writable_bare_tp`; `BPF_PROG` attached at `?tp_btf/bpf_testmod_test_read`; `BPF_PROG` attached at `?fentry/bpf_testmod_test_read`; `BPF_PROG` attached at `?fentry`; `BPF_PROG` attached at `?fentry/bpf_testmod:bpf_testmod_test_read`; `BPF_PROG` attached at `?fexit/bpf_testmod_test_read`; plus 3 additional SEC entry points. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`; local selftest headers `vmlinux.h`, `../test_kmods/bpf_testmod.h`; BPF helpers `bpf_probe_read_kernel`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Helper availability and pointer provenance rules vary by program type. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `?raw_tp/bpf_testmod_test_read`, `?raw_tp/bpf_testmod_test_write_bare_tp`, `?raw_tp.w/bpf_testmod_test_writable_bare_tp`, `?tp_btf/bpf_testmod_test_read`, `?fentry/bpf_testmod_test_read`, `?fentry`, `?fentry/bpf_testmod:bpf_testmod_test_read`, `?fexit/bpf_testmod_test_read`, and 3 more; CO-RE/BTF relocations resolving to the expected booleans, sizes, or field offsets; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
