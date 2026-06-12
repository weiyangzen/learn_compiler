# Research: sources/linux/tools/testing/selftests/bpf/progs/netif_receive_skb.c

## Purpose

`netif_receive_skb.c` is a netif_receive_skb tracepoint string/read coverage file in the BPF selftests. It builds BPF bytecode for `tp_btf/netif_receive_skb` and uses `BPF_MAP_TYPE_PERCPU_ARRAY` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `tp_btf/netif_receive_skb`.
- Maps/data stores: `BPF_MAP_TYPE_PERCPU_ARRAY`.
- Callable/program entry points: `__strncmp`, `BPF_PROG`, `trace_netif_receive_skb`.
- Local types: none declared in this file.
- Observable globals: `ret`, `num_subtests`, `ran_subtests`, `skip`.

## Control Flow

At runtime the loader attaches the program sections (`tp_btf/netif_receive_skb`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_core_type_id_kernel`, `bpf_snprintf_btf`, `bpf_map_lookup_elem`.

## Dependencies

- Includes: `btf_ptr.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf/bpf_core_read.h`, `bpf_misc.h`, `errno.h`.
- BPF helpers/kfunc-style calls: `bpf_core_type_id_kernel`, `bpf_snprintf_btf`, `bpf_printk`, `bpf_map_lookup_elem`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`tp_btf/netif_receive_skb`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Collection-node ownership and root/node BTF annotations must stay consistent; wrong container types are intentionally rejected by some variants.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
