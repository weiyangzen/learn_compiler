# Research: sources/linux/include/linux/tracepoint-defs.h

## Purpose
This header defines the low-level data structures shared by tracepoint declarations, static keys, BPF raw event maps, and tracepoint formatting helpers.

## Important APIs/data structures
- `struct trace_print_flags` and `struct trace_print_flags_u64` map numeric flag values to names for trace output.
- `struct tracepoint_func` stores a probe function, data pointer, priority, and optional RCU head.
- `struct tracepoint_ext` carries optional faultable and module metadata.
- `struct tracepoint` stores the tracepoint name, static key, optional static-call key/trampoline, iterator callback, RCU probe array, and extension pointer.
- `struct bpf_raw_event_map` associates a tracepoint with BPF raw event metadata.

## Control flow
Tracepoint declarations create `struct tracepoint` objects. Registration updates the RCU-protected function array and static key state. Fast paths check the static key and call the generated iterator only when probes are active.

## Dependencies
The header includes atomic and static-key definitions, and conditionally uses architecture PREL32 relocation support for tracepoint pointer tables.

## Integration points
It is consumed by `tracepoint.h`, generated trace events, BPF raw tracepoints, module tracepoint registration, and trace output flag decoding.

## Risks
The structure layout is performance-sensitive and used from generated code. RCU function arrays must remain valid while probes execute. Static-key and static-call state must match registration state to avoid missed or stale callbacks.

## Test/build signals
Signals include compiling tracepoints on architectures with and without PREL32 relocations, registering/unregistering probes, BPF raw tracepoint attachment, and confirming disabled tracepoints stay cheap.
