# Research: sources/linux/kernel/bpf/mmap_unlock_work.h

## Purpose
This header provides a small helper for deferring `mmap_read_unlock()` to `irq_work` when BPF code had to take or hold the mmap lock while interrupts are disabled. It avoids lock ordering problems with runqueue locks and PREEMPT_RT constraints.

## Important APIs/Data Structures
The main type is `struct mmap_unlock_irq_work`, containing `struct irq_work irq_work` and the `struct mm_struct *mm` to unlock later. The header declares per-CPU `mmap_unlock_work` and defines inline helpers `bpf_mmap_unlock_get_irq_work()` and `bpf_mmap_unlock_mm()`.

## Control Flow
Callers first ask `bpf_mmap_unlock_get_irq_work()` whether a deferred unlock can be used. If interrupts are disabled on non-RT kernels and the per-CPU irq work is not busy, the helper returns that work item; if the work item is busy or PREEMPT_RT is enabled, it signals fallback. `bpf_mmap_unlock_mm()` either unlocks immediately or records the mm, tells lockdep the rwsem was released, and queues irq work to release the lock outside interrupt-disabled context.

## Dependencies
The header depends on `<linux/irq_work.h>`, mmap lock APIs, per-CPU storage, lockdep rwsem annotations, IRQ state checks, and `CONFIG_PREEMPT_RT`.

## Integration Points
BPF code that looks up VMAs or user memory metadata while IRQs are disabled uses this helper to avoid calling `mmap_read_unlock()` directly in a problematic context. A C file elsewhere must define the per-CPU work item and irq work callback.

## Risks
Only one deferred unlock per CPU can be pending; if the work item is busy, callers must take a fallback path. PREEMPT_RT always forces fallback because trylocking mmap sem in interrupt-disabled context is not allowed. Misusing the helper could confuse lockdep or leak an mmap read lock.

## Test/Build Signals
Build signals include the matching `DECLARE_PER_CPU` definition and users compiling across RT and non-RT configurations. Runtime signals are lockdep-clean VMA lookup paths, absence of IRQ-disabled mmap unlock warnings, and correct fallback behavior when the per-CPU irq work is busy.
