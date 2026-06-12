# Research: sources/linux/samples/bpf/lwt_len_hist.bpf.c

## Purpose
Implements a lightweight tunnel BPF program that records packet length histogram buckets in a pinned percpu hash map.

## Important APIs/Data Structures
Defines pinned map `lwt_len_hist_map` keyed by log2 length and valued by per-CPU counts. Helpers `log2`, `log2l`, and entry point `do_len_hist` in section `len_hist`.

## Control Flow
`do_len_hist` computes the log2 bucket from `skb->len`, looks up the map value, atomically increments existing counts, or inserts an initial value of one, then returns `BPF_OK`.

## Dependencies
Depends on CO-RE `vmlinux.h`, `bpf_helpers.h`, LWT BPF route attachment, and bpffs map pinning by name.

## Integration Points
Attached by `lwt_len_hist.sh` through `ip route ... encap bpf`. Read by `lwt_len_hist_user.c` via `/sys/fs/bpf/tc/globals/lwt_len_hist_map`.

## Risks
Map key growth is bounded by `max_entries` but the user reader only supports keys below 64. Missing bpffs or route attachment support prevents runtime use.

## Test/Build Signals
Build produces `lwt_len_hist.bpf.o` with `vmlinux.h`. Runtime with netperf should populate the pinned histogram map.
