# Research: sources/linux/tools/perf/util/bpf_skel/augmented_raw_syscalls.bpf.c

## Purpose
BPF program set for perf trace syscall augmentation. It emits raw syscall payloads enriched with selected user pointer data such as paths, socket addresses, perf attributes, timespecs, and beautifier-driven argument payloads.

## Important APIs/data structures
- `__augmented_syscalls__` is a perf-event-array output map.
- `syscalls_sys_enter` and `syscalls_sys_exit` are tail-call program arrays keyed by syscall number.
- `augmented_args_payload`, `augmented_arg`, and `beauty_payload_enter` define output payload formats expected by perf trace.
- `beauty_map_enter` tells the generic augmenter which arguments and sizes to copy.
- Entry programs include raw dispatchers `sys_enter`/`sys_exit` and syscall-specific augmenters for connect, sendto, open, openat, rename, perf_event_open, and sleep calls.

## Control flow
Raw `sys_enter` filters excluded PIDs, copies the raw syscall args into per-CPU scratch space, tries generic beauty-map augmentation, then tail-calls a syscall-specific entry augmenter. Raw `sys_exit` similarly tail-calls exit augmentation. Specific programs read bounded user memory into scratch payloads and call `bpf_perf_event_output`; returning 1 means the event should fall back to unaugmented handling.

## Dependencies
Depends on BPF helpers, `vmlinux.h`, tracepoint layouts, perf-event-array output fds supplied by userspace, and userspace map population for PID filters, beauty maps, and tail-call arrays.

## Integration points
`bpf_trace_augment.c` loads and attaches the raw dispatchers, fills output map fds, and exposes map fds/program handles so perf trace can wire tail calls and beautifiers.

## Risks
Verifier constraints drive bounded buffer sizes, power-of-two masks, per-CPU scratch maps, and explicit bounds checks. Syscall tracepoint argument positions are ABI-specific. The sendto augmenter performs duplicate `bpf_probe_read_user` and does not set size/error fields like connect, which is a behavior worth watching.

## Test/build signals
Requires skeleton generation and a build-defined BPF environment. Runtime validation should confirm augmented payload decoding for supported syscalls and fallback behavior when user reads fail or tail-call entries are missing.
