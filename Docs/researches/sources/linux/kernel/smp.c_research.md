# Research: sources/linux/kernel/smp.c

## Purpose

This file implements generic SMP function-call helpers: queueing callbacks to run on one or more CPUs, handling call-function IPIs, flushing per-CPU callback queues, debugging stuck call-single-data locks, SMP boot CPU limits, CPU hotplug allocation, idle CPU wakeups, and workqueue-based CPU-pinned calls.

## Important APIs and Data Structures

- `struct call_function_data` holds per-CPU `call_single_data_t` storage and cpumasks used for multi-CPU calls.
- `cfd_data` is per-CPU aligned multi-call state.
- `call_single_queue` is a per-CPU lockless list of pending callback nodes.
- `trigger_backtrace`, `cur_csd`, `cur_csd_func`, and `cur_csd_info` support CSD lock stall diagnostics when enabled.
- Public call APIs include `smp_call_function_single()`, `smp_call_function_single_async()`, `smp_call_function_any()`, `smp_call_function_many()`, `smp_call_function()`, `on_each_cpu_cond_mask()`, and `smp_call_on_cpu()`.
- Queue/flush APIs include `__smp_call_single_queue()`, `generic_smp_call_function_single_interrupt()`, and `flush_smp_call_function_queue()`.
- CPU setup APIs include `smpcfd_prepare_cpu()`, `smpcfd_dead_cpu()`, `smpcfd_dying_cpu()`, `call_function_init()`, `setup_nr_cpu_ids()`, and `smp_init()`.

## Control Flow

CPU call-function state is initialized by `call_function_init()` and hotplug preparation. Each possible CPU has a `call_single_queue`, and each active CPU has cpumasks plus per-target `call_single_data_t` storage for multi-CPU calls.

Single-CPU calls enter through `smp_call_function_single()`. The caller disables preemption with `get_cpu()`, selects stack storage for synchronous calls or per-CPU CSD storage for asynchronous calls, fills `func` and `info`, and passes the CSD to `generic_exec_single()`. If the target is the current CPU, the callback executes locally with interrupts disabled. If the target is remote and online, the CSD is queued with `__smp_call_single_queue()` and an IPI is sent if the target queue was previously empty. Synchronous callers wait for `csd_unlock()`.

IPI handling enters `generic_smp_call_function_single_interrupt()`, which calls `__flush_smp_call_function_queue()` with interrupts disabled. The flush path removes and reverses the lockless list, warns about callbacks on offline CPUs, executes synchronous callbacks first to release waiters quickly, then asynchronous and IRQ work callbacks, and finally batches scheduler wakeup (`CSD_TYPE_TTWU`) entries through `sched_ttwu_pending()`.

Multi-CPU calls use `smp_call_function_many_cond()`. The caller must have preemption disabled. The function computes the online remote target set, applies an optional condition callback, locks and fills per-target CSDs, queues them, sends either one IPI or an IPI mask, optionally runs locally, and waits for remote CSDs when requested. `smp_call_function()` wraps this for all online CPUs except the caller, and `on_each_cpu_cond_mask()` adds local execution and conditional filtering.

## Dependencies

The file depends on IRQ work, RCU, percpu allocation, lockless lists, cpumasks, scheduler wakeup internals, CPU hotplug and SMP boot code, architecture IPI hooks, tracing for IPI/CSD events, jump labels for debug enablement, workqueues, completions, hypervisor vCPU pinning, and idle wakeup helpers.

## Integration Points

Architecture code calls the generic IPI handler after receiving a call-function interrupt and supplies `arch_send_call_function_single_ipi()` and `arch_send_call_function_ipi_mask()`. Scheduler code uses special CSD types for task wakeups. CPU hotplug uses prepare/dying/dead callbacks to allocate, flush, and free per-CPU call data. Kernel subsystems use the exported SMP call APIs to execute short non-blocking callbacks on remote CPUs. Workqueue-backed `smp_call_on_cpu()` integrates with `system_percpu_wq` for sleepable call contexts.

## Risks

Deadlock risk is high if synchronous calls are made with interrupts disabled or from non-task contexts; the code warns on those cases. CSD locking is memory-order sensitive: writers must publish callback fields before queueing, and targets must unlock only after callback completion where required. CPU hotplug races are handled by preemption disabling and explicit dying-CPU flushes; changes here can lose callbacks during offline transitions. Queue flush ordering matters because synchronous waiters should not be delayed behind unrelated asynchronous work. Debug stall detection can resend IPIs and optionally panic, so timeout configuration must be used carefully.

## Test and Build Signals

Build signals include SMP, CPU hotplug, CSD lock debug, tracing, PREEMPT_RT, and virtualization configurations. Runtime signals include SMP selftests, CPU hotplug stress while issuing synchronous and asynchronous calls, lockdep warnings for bad contexts, CSD stall diagnostics, IPI trace events, and tests that validate `smp_call_on_cpu()` return propagation and physical CPU pinning under hypervisors.
