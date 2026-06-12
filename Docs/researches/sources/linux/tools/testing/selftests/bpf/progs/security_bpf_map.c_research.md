# Research: sources/linux/tools/testing/selftests/bpf/progs/security_bpf_map.c

## Purpose

`security_bpf_map.c` is a LSM/security_bpf_map BPF attachment coverage file in the BPF selftests. It builds BPF bytecode for `fmod_ret/security_bpf_map`, `fentry/bpf_fentry_test1` and uses `BPF_MAP_TYPE_ARRAY`, `BPF_MAP_TYPE_HASH` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `fmod_ret/security_bpf_map`, `fentry/bpf_fentry_test1`.
- Maps/data stores: `BPF_MAP_TYPE_ARRAY`, `BPF_MAP_TYPE_HASH`.
- Callable/program entry points: `BPF_PROG`, `fmod_bpf_map`, `fentry_dummy1`.
- Local types: `map`.

## Control Flow

At runtime the loader attaches the program sections (`fmod_ret/security_bpf_map`, `fentry/bpf_fentry_test1`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_map_lookup_elem`, `bpf_map_update_elem`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`.
- BPF helpers/kfunc-style calls: `bpf_map_lookup_elem`, `bpf_map_update_elem`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`fmod_ret/security_bpf_map`, `fentry/bpf_fentry_test1`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
