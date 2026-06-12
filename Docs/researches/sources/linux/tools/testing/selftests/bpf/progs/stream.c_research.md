# Research: sources/linux/tools/testing/selftests/bpf/progs/stream.c

## Purpose

`stream.c` is a BPF stream verifier and allocation coverage file in the BPF selftests. It builds BPF bytecode for `syscall` and uses `BPF_MAP_TYPE_ARRAY`, `BPF_MAP_TYPE_ARENA` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `syscall`.
- Maps/data stores: `BPF_MAP_TYPE_ARRAY`, `BPF_MAP_TYPE_ARENA`.
- Callable/program entry points: `stream_exhaust`, `stream_cond_break`, `stream_deadlock`, `stream_syscall`, `stream_arena_write_fault`, `stream_arena_read_fault`, `subprog`, `stream_arena_subprog_fault`, `timer_cb`, `stream_arena_callback_fault`, `stream_print_stack_kfunc`, `stream_print_stack_invalid_id`, plus 1 more.
- Local types: `arr_elem`, `elem`.
- Observable globals: `size`, `fault_addr`.

## Control Flow

At runtime the loader attaches the program sections (`syscall`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_repeat`, `bpf_stream_printk`, `bpf_map_lookup_elem`, `bpf_res_spin_lock`, `bpf_res_spin_unlock`, `bpf_addr_space_cast`, `bpf_timer_init`, `bpf_timer_set_callback`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`, `bpf_experimental.h`, `bpf_arena_common.h`.
- BPF helpers/kfunc-style calls: `bpf_repeat`, `bpf_stream_printk`, `bpf_map_lookup_elem`, `bpf_res_spin_lock`, `bpf_res_spin_unlock`, `bpf_addr_space_cast`, `bpf_timer_init`, `bpf_timer_set_callback`, `bpf_timer_start`, `bpf_stream_print_stack`, `bpf_spin_lock`, `bpf_spin_unlock`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`syscall`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Lock ordering, unlock-on-all-paths, and helper restrictions are part of the contract; small control-flow edits can change verifier state.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
