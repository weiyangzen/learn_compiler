# Research: sources/linux/tools/virtio/virtio-trace/trace-agent-rw.c

## Purpose
Read/write worker implementation for the virtio trace agent.

## Important APIs/data structures
Provides `rw_thread_run()` and CPU binding helper logic for per-CPU trace reader threads.

Observed top-level signals: `#define _GNU_SOURCE`, `#define READ_WAIT_USEC	100000`, `static void bind_cpu(int cpu_num)`, `pthread_t rw_thread_run(struct rw_thread_info *rw_ti)`.

## Control flow
Each worker binds to a CPU when requested, repeatedly reads raw trace data, and writes it through configured output paths while respecting wait delays.

## Dependencies
Uses fcntl, stdio, stdlib, unistd, syscall APIs, pthreads via `trace-agent.h`.

## Integration points
Spawned by `trace-agent.c` for each CPU stream.

## Risks
Short reads, unavailable CPU affinity, and blocking file descriptors can reduce collection reliability.

## Test/build signals
Run with a small CPU set and verify each thread starts, binds if requested, and transfers trace bytes.
