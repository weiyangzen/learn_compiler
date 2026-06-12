# Research: sources/linux/io_uring/bpf-ops.h

## Purpose
`bpf-ops.h` declares io_uring BPF struct_ops data and the teardown hook used by ring lifecycle code.

## Important APIs/Data Structures
It defines region IDs `IOU_REGION_MEM`, `IOU_REGION_CQ`, and `IOU_REGION_SQ`. `struct io_uring_bpf_ops` contains a `loop_step` callback, user-provided `ring_fd`, and private kernel pointer. `io_unregister_bpf_ops()` is real when `CONFIG_IO_URING_BPF_OPS` is enabled and a no-op otherwise.

## Control Flow
The header has only inline no-op control flow in disabled configs. Enabled builds call into `bpf-ops.c` during ring teardown.

## Dependencies
It depends on `linux/io_uring_types.h` for `struct io_ring_ctx` and loop parameter types.

## Integration Points
`bpf-ops.c` installs the structure from BPF struct_ops registration into `ctx->bpf_ops` and `ctx->loop_step`. Other io_uring code can include this header without carrying BPF implementation details.

## Risks
The `priv` field is kernel-owned after registration; BPF/user data must not treat it as stable user state. Region IDs must stay aligned with kfunc handling in `bpf-ops.c`.

## Test/Build Signals
Config-matrix builds validate both real and stubbed `io_unregister_bpf_ops()` paths.
