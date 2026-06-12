# Research: sources/linux/io_uring/bpf_filter.h

## Purpose
`bpf_filter.h` exposes io_uring BPF filter hooks to the rest of the subsystem while providing stubs when BPF filtering is disabled.

## Important APIs/Data Structures
It declares `__io_uring_run_bpf_filters()`, `io_register_bpf_filter()`, `io_put_bpf_filters()`, and `io_bpf_filter_clone()` under `CONFIG_IO_URING_BPF`. The inline `io_uring_run_bpf_filters()` treats a null filter table as allow.

## Control Flow
Enabled builds call the real filter runner only when a filter pointer is present. Disabled builds return `-EINVAL` for registration, allow all requests at runtime, and make put/clone no-ops.

## Dependencies
It depends on the UAPI BPF filter structure and io_uring types supplied by includers.

## Integration Points
Restriction registration, cloning, teardown, and request filtering include this header to avoid direct dependency on `bpf_filter.c`.

## Risks
Disabled-config behavior deliberately allows runtime execution but rejects registration; callers must not assume filters exist after a failed registration. The forward-declared `struct io_bpf_filter __rcu **` table must be accessed through RCU-aware helpers in the implementation.

## Test/Build Signals
Config builds with `CONFIG_IO_URING_BPF=y` and disabled validate both the real ABI and stub semantics.
