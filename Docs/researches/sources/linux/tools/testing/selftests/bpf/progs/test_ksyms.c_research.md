# Research: sources/linux/tools/testing/selftests/bpf/progs/test_ksyms.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_ksyms.c` is a BPF selftest source whose purpose is to exercise kernel symbol and BTF ksym resolution from BPF programs. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `handler@raw_tp/sys_enter`.

## Control Flow

Control enters through `handler` attached at `raw_tp/sys_enter`. The main signal is verifier acceptance/rejection or mutation of global data visible through the skeleton.

## Dependencies

It depends on kernel/libbpf headers `<stdbool.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`; extern kernel symbols or kfunc declarations `bpf_link_fops`, `__start_BTF`, `__stop_BTF`, `__per_cpu_start`, `__weak`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading.

## Risks

BTF layout, CO-RE relocation, or symbol availability changes can flip expected load/runtime results. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `raw_tp/sys_enter`; GPL license metadata enabling GPL-only helpers where used.
