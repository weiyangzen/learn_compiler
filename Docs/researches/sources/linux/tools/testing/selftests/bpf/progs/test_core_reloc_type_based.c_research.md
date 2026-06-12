# Research: sources/linux/tools/testing/selftests/bpf/progs/test_core_reloc_type_based.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_core_reloc_type_based.c` is a BPF selftest source whose purpose is to exercise libbpf CO-RE relocation behavior for BTF type metadata and compatibility checks. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `test_core_type_based@raw_tracepoint/sys_enter`; data types `struct a_struct`, `struct a_complex_struct`, `union a_union`, `enum an_enum`, `struct core_reloc_type_based_output`, `typedef f`. The program contexts covered are raw tracepoint context, tracepoint context.

## Control Flow

Control enters through `test_core_type_based` attached at `raw_tracepoint/sys_enter`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<stdint.h>`, `<stdbool.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`; BPF helpers `bpf_core_type_exists`, `bpf_core_type_matches`, `bpf_core_type_size`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading.

## Risks

BTF layout, CO-RE relocation, or symbol availability changes can flip expected load/runtime results. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `raw_tracepoint/sys_enter`; CO-RE/BTF relocations resolving to the expected booleans, sizes, or field offsets; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
