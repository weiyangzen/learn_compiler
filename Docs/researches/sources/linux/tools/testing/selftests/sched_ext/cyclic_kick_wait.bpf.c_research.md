# Research: sources/linux/tools/testing/selftests/sched_ext/cyclic_kick_wait.bpf.c

## Purpose
Implements a scheduler that creates a three-CPU `SCX_KICK_WAIT` ring to stress forward progress and avoid cyclic wait deadlock.

## Important APIs/Data Structures
Read-only inputs `test_cpu_a`, `test_cpu_b`, and `test_cpu_c` select the ring. BSS counters track enqueue and wait-kick counts. Key callbacks are `cyclic_kick_wait_enqueue` and `cyclic_kick_wait_exit`.

## Control Flow
On enqueue from a selected CPU, the callback inserts local preemptively and kicks the next CPU in the ring with `SCX_KICK_WAIT`; other CPUs insert globally. Exit records UEI for userspace validation.

## Dependencies
Depends on `scx/common.bpf.h`, `scx_bpf_kick_cpu()`, DSQ insert APIs, and rodata values populated by userspace before load.

## Integration Points
Paired with `cyclic_kick_wait.c`, which picks eligible CPUs, populates rodata, starts worker threads pinned to those CPUs, and checks UEI/counters.

## Risks
The test requires at least three CPUs in the current affinity mask. The scheduler deliberately creates wait pressure, so kernel regressions can manifest as hangs; timeout is set to 1000 ms.

## Test/Build Signals
Runtime pass requires no unexpected UEI exit and workers joining successfully under cyclic kick load.
