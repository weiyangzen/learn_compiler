# Research: sources/linux/tools/sched_ext/include/scx/user_exit_info.bpf.h

## Purpose
This BPF-side header defines how sched_ext BPF programs publish exit status, messages, and debug dumps to userspace skeleton data sections.

## Important APIs/Data Structures
`UEI_DEFINE(name)` declares a resizable dump buffer, a rodata dump length, and a `struct user_exit_info` in `.data`. `UEI_RECORD(name, ei)` copies `reason`, `msg`, optional dump text, and optional `exit_code` from `struct scx_exit_info`, then updates `kind` with an atomic compare-and-swap to provide a memory barrier.

## Control Flow
Schedulers call `UEI_RECORD()` from their `ops.exit` callback. The macro copies strings using `bpf_probe_read_kernel_str()` and conditionally reads `exit_code` with a CO-RE field-existence check.

## Dependencies
It depends on `vmlinux.h`, `bpf_core_read.h`, `user_exit_info_common.h`, and BPF-side `RESIZABLE_ARRAY()` from the common header include path.

## Integration Points
Every listed sched_ext BPF scheduler defines `UEI_DEFINE(uei)` and records exit info in its exit callback. Userspace reads the matching data via `UEI_EXITED()` and `UEI_REPORT()`.

## Risks
Dump buffer sizing must be set by userspace before load; otherwise dump truncation or invalid sizing can occur. The macro assumes `ei->reason`, `ei->msg`, and `ei->dump` are readable kernel strings.

## Test/Build Signals
Successful scheduler exit should produce populated `uei.kind`, `reason`, `msg`, and optional dump text. Userspace reporting confirms the BPF-to-user data path.
