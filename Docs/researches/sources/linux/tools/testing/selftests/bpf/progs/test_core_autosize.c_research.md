# Research: sources/linux/tools/testing/selftests/bpf/progs/test_core_autosize.c

## Purpose

This CO-RE relocation selftest attaches to syscall tracepoints and records whether field, type, enum, size, offset, flavor, or kernel-BTF relocations resolve as expected for the local test structures.

## Important APIs/Data Structures

- Functions/program labels: `handle_samesize`, `handle_downsize`, `handle_probed`, `handle_signed`.
- BPF helpers/kfunc calls: `bpf_core_read_int`, `bpf_core_read`, `bpf_core_field_size`.
- Important structs/types referenced or declared include `test_struct___samesize`, `test_struct___downsize`, `test_struct___signed`, `test_struct___real`.
- Compile-time configuration/macros visible in the file include `bpf_core_read_int=bpf_core_read`, `bpf_core_read_int`.
- Global state used as selftest signals includes `__off`.

## Control Flow

- The program attaches to a syscall tracepoint, performs CO-RE reads or existence/size queries against local test structures, and writes results into global output variables for user-space comparison.

## Dependencies

- Direct includes: `linux/bpf.h`, `stdint.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`.
- Runtime helper/kfunc dependencies: `bpf_core_read_int`, `bpf_core_read`, `bpf_core_field_size`.
- Depends on BTF/CO-RE relocation metadata emitted by clang and consumed by libbpf during selftest loading.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `raw_tp/sys_exit`, `raw_tp/sys_enter`.
- Integrates with CO-RE test data definitions; the harness compares output globals with expected relocation results.

## Risks

- Results depend on BTF layout and CO-RE relocation semantics; local structure-name flavors and field existence checks must match harness expectations.
- Optimizing away output globals or changing section names can make user-space comparisons fail even if the C code compiles.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: output globals or map values are compared against expected BTF/CO-RE relocation results.
