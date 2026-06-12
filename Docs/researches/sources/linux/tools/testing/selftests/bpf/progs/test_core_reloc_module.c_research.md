# Research: sources/linux/tools/testing/selftests/bpf/progs/test_core_reloc_module.c

## Purpose

This CO-RE relocation selftest attaches to syscall tracepoints and records whether field, type, enum, size, offset, flavor, or kernel-BTF relocations resolve as expected for the local test structures.

## Important APIs/Data Structures

- Functions/program labels: `BPF_PROG`.
- BPF helpers/kfunc calls: `bpf_get_current_pid_tgid`, `bpf_core_type_size`, `bpf_core_type_exists`, `bpf_core_field_exists`.
- Important structs/types referenced or declared include `bpf_testmod_test_read_ctx`, `core_reloc_module_output`, `task_struct`.
- Global state used as selftest signals includes `len`, `off`.

## Control Flow

- The program attaches to a syscall tracepoint, performs CO-RE reads or existence/size queries against local test structures, and writes results into global output variables for user-space comparison.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`, `bpf/bpf_tracing.h`.
- Runtime helper/kfunc dependencies: `bpf_get_current_pid_tgid`, `bpf_core_type_size`, `bpf_core_type_exists`, `bpf_core_field_exists`.
- Depends on BTF/CO-RE relocation metadata emitted by clang and consumed by libbpf during selftest loading.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `raw_tp/bpf_testmod_test_read`, `tp_btf/bpf_testmod_test_read`.
- Integrates with CO-RE test data definitions; the harness compares output globals with expected relocation results.

## Risks

- Results depend on BTF layout and CO-RE relocation semantics; local structure-name flavors and field existence checks must match harness expectations.
- Optimizing away output globals or changing section names can make user-space comparisons fail even if the C code compiles.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: output globals or map values are compared against expected BTF/CO-RE relocation results.
