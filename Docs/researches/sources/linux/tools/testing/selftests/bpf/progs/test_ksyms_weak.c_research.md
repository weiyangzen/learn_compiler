# Research: sources/linux/tools/testing/selftests/bpf/progs/test_ksyms_weak.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_ksyms_weak.c` is a BPF selftest source whose purpose is to exercise kernel symbol and BTF ksym resolution from BPF programs. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `pass_handler@raw_tp/sys_enter`; data types `struct rq`, `struct task_struct`.

## Control Flow

Control enters through `pass_handler` attached at `raw_tp/sys_enter`. The entry points delegate to local helpers such as `bpf_testmod_test_mod_kfunc`, `invalid_kfunc` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_task_acquire`, `bpf_testmod_test_mod_kfunc`, `bpf_per_cpu_ptr`, `bpf_ksym_exists`; extern kernel symbols or kfunc declarations `__weak`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

BTF layout, CO-RE relocation, or symbol availability changes can flip expected load/runtime results. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `raw_tp/sys_enter`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
