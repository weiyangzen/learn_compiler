# Research: sources/linux/include/uapi/linux/rseq.h

## Purpose
`rseq.h` defines the restartable sequences userspace ABI. It gives libc and high-performance runtimes a way to register per-thread state that the kernel updates on CPU migration, preemption, and signal delivery so short critical sections can run without atomic operations in the common case.

## Important APIs/Data Structures
`struct rseq` is the per-thread registration area containing CPU identifiers, current critical-section pointer, flags, and node/mm concurrency IDs. `struct rseq_cs` describes a restartable critical section with version, flags, start IP, post-commit offset, and abort IP. Enums and macros define ABI versions, feature size, registration flags, critical-section flags such as no-restart-on-preempt/signal/migrate, signature placement, and special CPU-id values.

## Control Flow
Userspace registers a `struct rseq` pointer with the `rseq` syscall for each thread. Before entering a critical section it stores the active `rseq_cs` pointer, executes a short instruction sequence, and reaches the post-commit point. If the kernel observes a restart condition before commit, it clears or updates state and redirects execution to the abort handler described by `rseq_cs`.

## Dependencies
The header depends on Linux fixed-width types and architecture-specific syscall and instruction ABI conventions. Correct use also depends on compiler barriers and assembly sequences outside this header.

## Integration Points
Integration points include libc thread startup/teardown, memory allocators, schedulers, per-CPU data structures, JITs, and kernel scheduler paths that update registered rseq areas.

## Risks
This ABI is extremely layout- and ordering-sensitive. Incorrect alignment, stale `rseq_cs` pointers, wrong signature values, or missing compiler barriers can corrupt per-CPU data. Runtimes must handle kernels with smaller feature sizes and must unregister or reset state correctly around thread exit and clone behavior.

## Test/Build Signals
Signals include UAPI compile tests, libc rseq registration tests, migration/preemption abort tests, feature-size probing, and stress tests that verify per-CPU operations remain correct under signals and CPU hotplug.

