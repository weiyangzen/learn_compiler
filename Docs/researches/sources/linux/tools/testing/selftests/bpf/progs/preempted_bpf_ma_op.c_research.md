# Research: sources/linux/tools/testing/selftests/bpf/progs/preempted_bpf_ma_op.c

## Purpose

`preempted_bpf_ma_op.c` is a preempted map-allocator operation coverage file in the BPF selftests. It builds BPF bytecode for `fentry/bpf_fentry_test1`, `fentry/bpf_fentry_test2`, `fentry/bpf_fentry_test3`, `fentry/bpf_fentry_test4` and uses `BPF_MAP_TYPE_ARRAY` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `fentry/bpf_fentry_test1`, `fentry/bpf_fentry_test2`, `fentry/bpf_fentry_test3`, `fentry/bpf_fentry_test4`.
- Maps/data stores: `BPF_MAP_TYPE_ARRAY`.
- Callable/program entry points: `del_array`, `add_array`, `del_then_add_array`, `BPF_PROG2`, `test0`, `test1`, `test2`, `test3`.
- Local types: `bin_data`, `map_value`.
- Observable globals: `nomem_err`.

## Control Flow

At runtime the loader attaches the program sections (`fentry/bpf_fentry_test1`, `fentry/bpf_fentry_test2`, `fentry/bpf_fentry_test3`, `fentry/bpf_fentry_test4`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_map_lookup_elem`, `bpf_kptr_xchg`, `bpf_obj_drop`, `bpf_obj_new`, `bpf_loop`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf_experimental.h`.
- BPF helpers/kfunc-style calls: `bpf_map_lookup_elem`, `bpf_kptr_xchg`, `bpf_obj_drop`, `bpf_obj_new`, `bpf_loop`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`fentry/bpf_fentry_test1`, `fentry/bpf_fentry_test2`, `fentry/bpf_fentry_test3`, `fentry/bpf_fentry_test4`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Lock ordering, unlock-on-all-paths, and helper restrictions are part of the contract; small control-flow edits can change verifier state.
- Allocated BPF objects and refcounted pointers must be released or transferred exactly once, otherwise the verifier will reject or lifetime bugs will be masked.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
