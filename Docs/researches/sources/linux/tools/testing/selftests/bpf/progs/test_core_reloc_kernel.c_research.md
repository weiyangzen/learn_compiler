# Research: sources/linux/tools/testing/selftests/bpf/progs/test_core_reloc_kernel.c

## Purpose

This CO-RE relocation selftest attaches to syscall tracepoints and records whether field, type, enum, size, offset, flavor, or kernel-BTF relocations resolve as expected for the local test structures.

## Important APIs/Data Structures

- Functions/program labels: `test_core_kernel`.
- BPF helpers/kfunc calls: `bpf_core_read`, `bpf_get_current_task`, `bpf_get_current_pid_tgid`, `bpf_core_type_matches`.
- Important structs/types referenced or declared include `core_reloc_kernel_output`, `task_struct`, `mm_struct___wrong`, `task_struct___local`.
- Compile-time configuration/macros visible in the file include `CORE_READ`.

## Control Flow

- The program attaches to a syscall tracepoint, performs CO-RE reads or existence/size queries against local test structures, and writes results into global output variables for user-space comparison.

## Dependencies

- Direct includes: `linux/bpf.h`, `stdint.h`, `stdbool.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`.
- Runtime helper/kfunc dependencies: `bpf_core_read`, `bpf_get_current_task`, `bpf_get_current_pid_tgid`, `bpf_core_type_matches`.
- Depends on BTF/CO-RE relocation metadata emitted by clang and consumed by libbpf during selftest loading.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `raw_tracepoint/sys_enter`.
- Integrates with CO-RE test data definitions; the harness compares output globals with expected relocation results.

## Risks

- Results depend on BTF layout and CO-RE relocation semantics; local structure-name flavors and field existence checks must match harness expectations.
- Optimizing away output globals or changing section names can make user-space comparisons fail even if the C code compiles.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: output globals or map values are compared against expected BTF/CO-RE relocation results.
