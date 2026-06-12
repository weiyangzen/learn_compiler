# Research: sources/linux/include/linux/smp.h

## Purpose
This header defines the generic SMP API for cross-CPU function calls, CPU startup/stop hooks, reschedule IPIs, CPU-id accessors, panic/crash CPU stopping, and UP fallbacks. It is the common contract between core kernel code and architecture-specific SMP implementations.

## Important APIs/Data Structures
Important types are `smp_call_func_t`, `smp_cond_func_t`, `struct __call_single_data`, and `call_single_data_t`. Key APIs include `smp_call_function_single()`, `smp_call_function_single_async()`, `smp_call_function()`, `smp_call_function_many()`, `smp_call_function_any()`, `on_each_cpu()`, `on_each_cpu_mask()`, `on_each_cpu_cond()`, `smp_send_stop()`, `smp_send_reschedule()`, `smp_prepare_boot_cpu()`, `smp_prepare_cpus()`, `__cpu_up()`, `smp_cpus_done()`, `smp_init()`, `smp_setup_processor_id()`, `smp_call_on_cpu()`, and CSD debug helpers.

## Control Flow
Cross-CPU calls build a call-single-data node containing a function and info pointer, enqueue it on a target CPU call queue, and optionally wait for completion. `on_each_cpu*()` variants select online CPUs by mask or predicate and reuse the same call-function machinery. During boot, architecture/core code prepares the boot CPU, prepares secondary CPUs, brings them up, finishes CPU initialization, and initializes call-function infrastructure. UP builds compile most SMP operations into direct local calls or no-ops while preserving source compatibility.

## Dependencies
It depends on error/types/list/cpumask/init helpers, `smp_types.h` for the shared call node layout, optional preemption/debug-preempt support, architecture `asm/smp.h`, tracing for reschedule IPIs, thread/task declarations, and CPU hotplug/call-function implementation files.

## Integration Points
Scheduler, RCU, TLB shootdown, stop-machine, CPU hotplug, panic/crash handling, and many subsystems use this header to run callbacks on specific CPUs or all CPUs. Architecture code supplies `raw_smp_processor_id()`, reschedule IPI delivery, CPU bring-up, and stop behavior.

## Risks
Callbacks passed to `on_each_cpu*()` must be fast and non-blocking in the documented contexts. Misusing `smp_processor_id()` without stable CPU affinity/preemption state triggers debug warnings and can create per-CPU data races. Async call-single data must remain valid until completion. UP fallback behavior can hide SMP-only ordering or lifetime bugs until SMP builds are tested.

## Test/Build Signals
Build with `CONFIG_SMP` enabled and disabled, with `CONFIG_DEBUG_PREEMPT` and `CONFIG_CSD_LOCK_WAIT_DEBUG` coverage. Runtime signals include CPU hotplug success, cross-CPU function selftests, reschedule IPI tracing, panic/crash stop behavior, and absence of stuck CSD diagnostics.
