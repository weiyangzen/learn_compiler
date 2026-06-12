# Research: sources/linux/tools/sched_ext/scx_userland.h

## Purpose

`scx_userland.h` defines the shared task record passed from the BPF half of `scx_userland` to its userspace scheduler. It is the minimal ABI between the two components.

## Important APIs/Data Structures

`struct scx_userland_enqueued_task` contains `pid`, `sum_exec_runtime`, and `weight` for one runnable task exported to userspace. Include guards keep the header safe for both BPF and userspace compilation.

## Control Flow

The header has no control flow. `scx_userland.bpf.c` fills this structure before pushing it into the `enqueued` queue map, and `scx_userland.c` consumes it to update vruntime and list placement.

## Dependencies

The structure relies on kernel-style integer typedefs `__s32` and `u64` being available from the including context. It intentionally avoids pulling in heavy headers.

## Integration Points

It connects the BPF queue map value format to userspace parsing. Any change here must be reflected in both the BPF skeleton layout and userspace scheduler calculations.

## Risks

There is no explicit versioning or size negotiation. Field type changes could silently alter BPF map value layout if both sides are not rebuilt together. The record carries PID rather than a stable task reference, so the consumer must tolerate PID exit/reuse races in cooperation with the BPF side.

## Test/Build Signals

Successful compilation of both `scx_userland.bpf.c` and `scx_userland.c` validates typedef availability and layout agreement. Runtime queue drain success demonstrates that userspace interprets map records correctly.
