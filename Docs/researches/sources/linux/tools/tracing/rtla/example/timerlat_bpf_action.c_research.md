# Research: sources/linux/tools/tracing/rtla/example/timerlat_bpf_action.c

## Purpose
This file is a minimal BPF action program example for RTLA timerlat. It is intended to be loaded as a tail-call action when the timerlat BPF collector detects a stop threshold.

## Important APIs/Data Structures
It defines `char LICENSE[] SEC("license") = "GPL"`, a CO-RE-preserved `trace_event_raw_timerlat_sample` structure with `timer_latency`, and `SEC("tp/timerlat_action") int action_handler(...)`. The handler uses `bpf_printk()` to print the observed latency.

## Control Flow
When registered through the userspace loader, the main RTLA timerlat BPF program tail-calls this `action_handler()` on threshold. The handler prints the latency and returns 0.

## Dependencies
The file depends on Linux BPF headers, `bpf_tracing.h`, clang's BPF target, and the RTLA Makefile's BPF example target. It must expose a function named `action_handler` because `timerlat_load_bpf_action_program()` searches for that symbol.

## Integration Points
`sources/linux/tools/tracing/rtla/Makefile` builds this into `example/timerlat_bpf_action.o` when BPF skeleton support is enabled. `timerlat_bpf.c` loads the object, finds `action_handler`, and stores its fd in the `bpf_action` program array.

## Risks
This is an example, not a robust action policy. `bpf_printk()` can be expensive and rate-limited. The tracepoint structure must remain compatible with the expected timerlat action context.

## Test/Build Signals
Build signal is successful `make examples` or the `example/timerlat_bpf_action.o` target with clang BPF support. Runtime signal is visible BPF trace output after loading it through RTLA's BPF action option and hitting a timerlat threshold.
