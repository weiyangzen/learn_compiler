# Research: sources/linux/io_uring/bpf-ops.c

## Purpose
`bpf-ops.c` adds BPF struct_ops support for io_uring, allowing a BPF program to install `io_uring_bpf_ops` callbacks on a compatible ring and use io_uring-specific kfuncs.

## Important APIs/Data Structures
It registers kfuncs `bpf_io_uring_submit_sqes()` and `bpf_io_uring_get_region()`, defines verifier access hooks, and registers a `struct bpf_struct_ops` named `io_uring_bpf_ops`. `io_bpf_ctrl_mutex`, `loop_params_type`, `io_bpf_ops_stubs`, and `ctx->bpf_ops`/`ctx->loop_step` are central state.

## Control Flow
At init, `io_uring_bpf_init()` registers struct_ops; `bpf_io_init()` locates `iou_loop_params` BTF and registers kfuncs. On BPF link registration, `bpf_io_reg()` resolves the ring fd, locks global and ring mutexes, and installs ops if the ring supports deferred taskrun and is not SQPOLL/IOPOLL. Unregistration clears the callbacks under the same locks.

## Dependencies
The file depends on BPF verifier and BTF APIs, io_uring loop/memmap/register helpers, `io_submit_sqes()`, mapped region helpers, and `CONFIG_IO_URING_BPF_OPS` build selection.

## Integration Points
`bpf-ops.h` defines the ops structure and unregister hook. Ring teardown calls `io_unregister_bpf_ops()` to detach installed BPF callbacks. BPF programs can call the registered kfuncs to submit SQEs and access mapped SQ/CQ/parameter regions.

## Risks
Locking order is critical: `io_bpf_ctrl_mutex` coordinates global installs while `ctx->uring_lock` protects ring state. Region access requires the ring lock and validates requested buffer size. Verifier access permits only read access and restricted `iou_loop_params` fields.

## Test/Build Signals
Build requires BPF syscall, JIT, and BTF debug info. Runtime registration failures log `io_uring: Failed to ...`; successful BPF link attach/detach and ring teardown exercise the path.
