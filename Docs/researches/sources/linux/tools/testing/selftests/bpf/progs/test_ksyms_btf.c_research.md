# Research: sources/linux/tools/testing/selftests/bpf/progs/test_ksyms_btf.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_ksyms_btf.c` is a BPF selftest source whose purpose is to exercise kernel symbol and BTF ksym resolution from BPF programs. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `handler@raw_tp/sys_enter`; data types `struct fields`, `struct rq`, `struct type`.

## Control Flow

Control enters through `handler` attached at `raw_tp/sys_enter`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_get_smp_processor_id`, `bpf_per_cpu_ptr`, `bpf_this_cpu_ptr`; extern kernel symbols or kfunc declarations `runqueues`, `bpf_prog_active`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

BTF layout, CO-RE relocation, or symbol availability changes can flip expected load/runtime results. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `raw_tp/sys_enter`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
