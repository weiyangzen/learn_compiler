# Research: sources/linux/tools/sched_ext/scx_simple.bpf.c

## Purpose

`scx_simple.bpf.c` implements a minimal sched_ext scheduler that can run either as a global FIFO scheduler or as a global weighted virtual-time scheduler. It is primarily an example of DSQ use, basic stats, and userspace exit reporting.

## Important APIs/Data Structures

`fifo_sched` is a read-only volatile option set by userspace before load. `stats` is a per-CPU array with local and global enqueue counters. `vtime_now` tracks global virtual time for weighted scheduling. `SHARED_DSQ` is a custom dispatch queue used for FIFO or vtime priority insertion. Struct ops callbacks include `simple_select_cpu`, `simple_enqueue`, `simple_dispatch`, `simple_running`, `simple_stopping`, `simple_enable`, `simple_init`, and `simple_exit`.

## Control Flow

`simple_init()` creates the shared DSQ. When a task wakes, `simple_select_cpu()` asks the default helper for a CPU and directly inserts locally if the target CPU is idle. Otherwise `simple_enqueue()` inserts into the shared DSQ, using FIFO mode or vtime mode. `simple_dispatch()` moves one task from the shared DSQ to the local DSQ. In vtime mode, running/stopping callbacks advance `vtime_now` and charge consumed slice scaled by inverse task weight.

## Dependencies

The file depends on `scx/common.bpf.h`, sched_ext DSQ helpers, task weight scaling helpers, BPF struct ops, and UEI exit-record helpers. It also depends on task fields exposed to BPF, especially `p->scx.dsq_vtime` and `p->scx.slice`.

## Integration Points

`scx_simple.c` configures `fifo_sched`, attaches `simple_ops`, and reads the `stats` map. Kernel sched_ext integration occurs through named struct ops and the custom DSQ created at init. UEI allows the loader to detect clean exit, error, or restart requests.

## Risks

The scheduler is intentionally global and does not optimize locality or preemption. The `vtime_now` update is racy across CPUs by design, with temporary fairness error accepted. FIFO mode can starve interactive work under saturating threads. Yield accounting treats a yielded task as having consumed its full remaining slice unless refined.

## Test/Build Signals

Build/load success requires BPF verifier acceptance and successful DSQ creation. Runtime stats should show local/global enqueue counts from `scx_simple.c`. FIFO mode can be exercised with `-f`; vtime mode is the default. UEI output reports sched_ext termination details.
