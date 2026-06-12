# Research: sources/linux/tools/testing/selftests/bpf/progs/normal_map_btf.c

## Purpose

`normal_map_btf.c` is a BTF-described map value and list-head coverage file in the BPF selftests. It builds BPF bytecode for no attach section beyond maps/license and uses `BPF_MAP_TYPE_ARRAY` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`.
- Maps/data stores: `BPF_MAP_TYPE_ARRAY`.
- Callable/program entry points: `add_to_list_in_array`.
- Local types: `node_data`, `map_value`.
- Observable globals: `pid`, `done`.

## Control Flow

At runtime the loader attaches the program sections (none). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_get_current_pid_tgid`, `bpf_map_lookup_elem`, `bpf_obj_new`, `bpf_spin_lock`, `bpf_list_push_back`, `bpf_spin_unlock`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`, `bpf_experimental.h`.
- BPF helpers/kfunc-style calls: `bpf_get_current_pid_tgid`, `bpf_map_lookup_elem`, `bpf_obj_new`, `bpf_spin_lock`, `bpf_list_push_back`, `bpf_spin_unlock`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (map-only or include-only definitions) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Lock ordering, unlock-on-all-paths, and helper restrictions are part of the contract; small control-flow edits can change verifier state.
- Allocated BPF objects and refcounted pointers must be released or transferred exactly once, otherwise the verifier will reject or lifetime bugs will be masked.
- Collection-node ownership and root/node BTF annotations must stay consistent; wrong container types are intentionally rejected by some variants.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
