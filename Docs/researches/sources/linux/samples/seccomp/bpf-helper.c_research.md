# Research: sources/linux/samples/seccomp/bpf-helper.c

## Purpose
Implement helper routines for the seccomp BPF macro layer.

## Important APIs/Data Structures
Operates on `struct bpf_labels`, `struct __bpf_label`, and `struct sock_filter`. Sentinel jump fields distinguish symbolic `JUMP` and `LABEL` instructions.

## Control Flow
`bpf_resolve_jumps` walks the filter backward, records label locations, rewrites symbolic jumps into relative offsets, and reports unresolved or duplicate labels. `seccomp_bpf_label` interns label names and returns IDs. `seccomp_bpf_print` dumps filters for debugging.

## Dependencies
Depends on `bpf-helper.h`, libc I/O, and classic BPF instruction definitions.

## Integration Points
Used by `bpf-fancy.c` before installing its seccomp program.

## Risks
The resolver assumes only forward jumps, matching classic BPF constraints. Label storage is capped by `BPF_LABELS_MAX`.

## Test/Build Signals
Successful link of `bpf-fancy`; runtime resolver errors print unresolved or duplicate label names.
