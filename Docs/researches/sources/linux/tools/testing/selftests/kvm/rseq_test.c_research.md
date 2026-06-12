# Research: sources/linux/tools/testing/selftests/kvm/rseq_test.c

## Purpose
This selftest checks that KVM_RUN correctly handles task migration and restartable sequences state. It repeatedly migrates the VCPU thread across CPUs while the guest exits through `GUEST_SYNC`, then verifies the rseq CPU ID matches the scheduler CPU ID after each stable migration window.

## Important APIs/Data Structures
The test embeds `../rseq/rseq.c` and uses `rseq_register_current_thread()`, `rseq_current_cpu_raw()`, and `rseq_unregister_current_thread()`. `possible_mask`, `min_cpu`, and `max_cpu` describe the usable affinity set. `atomic_t seq_cnt` acts as a seqlock-like migration marker shared between the migration thread and read-side checks.

## Control Flow
`main()` parses `-u` and `-l`, captures allowed CPUs, requires at least two usable CPUs, registers rseq, creates a dummy KVM VM, and starts `migration_worker()`. The worker loops `NR_TASK_MIGRATIONS` times, temporarily pins the VCPU thread to each usable CPU, marks migration begin/end by incrementing `seq_cnt`, and sleeps 1 to 10 microseconds. The main loop runs the guest and repeatedly reads `getcpu()` and rseq CPU ID until `seq_cnt` is stable and even, then asserts both CPU IDs match.

## Dependencies
It depends on Linux rseq support, pthreads, CPU affinity syscalls, KVM selftest VM/ucall helpers, and architecture-neutral dummy guest support. Optional `/dev/cpu_dma_latency` use can suppress deep sleep latency when requested with `-l`.

## Integration Points
The KVM integration is intentionally minimal: `guest_code()` loops on `GUEST_SYNC(0)`, creating frequent KVM exits while Linux handles pending migration work around KVM_RUN. The rseq integration is external to KVM but exercises a kernel path where KVM context must not leave rseq CPU state stale.

## Risks
The test is timing-sensitive by design. Low-power wakeup latency, tiny CPU affinity masks, or slow `getcpu()` implementations can reduce the number of KVM_RUN iterations and trigger the sanity assertion. The sequence counter must bracket affinity changes with memory barriers, otherwise false positives are possible.

## Test/Build Signals
The test skips if fewer than two CPUs are usable. A passing run completes all migrations, sees matching rseq and scheduler CPU IDs, and performs at least half as many KVM_RUNs as migrations unless `-u` disables that sanity check.
