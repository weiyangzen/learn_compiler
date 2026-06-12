# Research: sources/linux/lib/nmi_backtrace.c

## Purpose
`nmi_backtrace.c` provides generic NMI-triggered CPU stack dump coordination for architectures that define `arch_trigger_cpumask_backtrace`.

## Important APIs/Data Structures
- `backtrace_mask` tracks CPUs still expected to dump a backtrace.
- `backtrace_flag` serializes concurrent trigger attempts.
- `nmi_trigger_cpumask_backtrace()` prepares the mask, invokes the architecture raise callback, waits for completion, and flushes printk output.
- `nmi_cpu_backtrace()` is called on target CPUs to print register or stack state and clear their bit.
- `backtrace_idle` is a module parameter controlling whether idle CPUs are dumped.

## Control Flow
The trigger path disables migration with `get_cpu()`, rejects concurrent triggers, copies and optionally filters the CPU mask, dumps the current CPU locally, asks the architecture to raise NMIs to remaining CPUs, then polls for up to 10 seconds while touching the softlockup watchdog. Each NMI handler checks its bit, serializes printk, skips idle CPUs unless configured otherwise, prints registers or a stack, clears the bit, and reports whether it handled the NMI.

## Dependencies
The implementation depends on CPU masks, printk synchronization, architecture NMI backtrace hooks, scheduler idle detection, softlockup watchdog maintenance, and NMI stall diagnostics.

## Integration Points
Architecture code supplies the NMI-raising callback and calls `nmi_cpu_backtrace()` from its NMI path. Kernel diagnostics use this library to collect system-wide stack state during lockups or debugging events.

## Risks
If an architecture does not define `arch_trigger_cpumask_backtrace`, the file compiles out the functionality. Stuck CPUs leave bits set until stall reporting. Printing from NMI context is inherently constrained, so output can be delayed or interleaved despite explicit synchronization.

## Test/Build Signals
Compile coverage depends on an architecture enabling the backtrace hook. Runtime signals include "Sending NMI" logs, per-CPU backtrace warnings, idle-skip messages, stall checks, and successful clearing of `backtrace_mask`.

