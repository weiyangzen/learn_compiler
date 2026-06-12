# Research: sources/linux/include/linux/vtime.h

## Purpose
This header declares virtual CPU time accounting hooks and inline state transitions for user, guest, idle, kernel, hardirq, and softirq accounting.

## Important APIs/data structures
- Common hooks include `vtime_account_kernel()` and `vtime_account_idle()` under `CONFIG_VIRT_CPU_ACCOUNTING`.
- Generic accounting hooks include user/guest enter/exit and idle initialization under `CONFIG_VIRT_CPU_ACCOUNTING_GEN`.
- Native accounting hooks include IRQ, softirq, hardirq, and flush operations under `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`.
- `vtime_accounting_enabled*()` helpers report whether context-tracking-based vtime is active.
- `vtime_task_switch()` dispatches to native or generic task-switch accounting.
- `vtime_account_guest_enter()` and `vtime_account_guest_exit()` set or clear `PF_VCPU`, with accounting when enabled.
- `account_softirq_*()` and `account_hardirq_*()` combine vtime and IRQ-time accounting.

## Control flow
Scheduler, context tracking, KVM/guest transitions, and interrupt entry/exit paths call the inline helpers. Depending on configuration, the helpers either perform detailed vtime accounting, consult context tracking before accounting, or simply maintain `PF_VCPU` for guest state.

## Dependencies
It depends on context tracking state and scheduler/task definitions. IRQ accounting uses `SOFTIRQ_OFFSET`, `HARDIRQ_OFFSET`, `current`, and `PF_VCPU` from scheduler and interrupt infrastructure.

## Integration points
Scheduler task switches, tickless CPU accounting, guest virtualization entry/exit, and interrupt accounting integrate here. It also interfaces with `CONFIG_IRQ_TIME_ACCOUNTING` through `irqtime_account_irq()`.

## Risks
Incorrect enter/exit pairing can leave `PF_VCPU` set or clear incorrectly and skew accounting. In generic mode, context tracking controls whether expensive accounting happens; callers must not assume it is always active. IRQ offset misuse can misclassify CPU time.

## Test/build signals
Build native, generic, IRQ-time, and no-vtime configurations. Runtime signals include sane per-task user/system/guest time, correct accounting across VM entry/exit, interrupt-heavy workload accounting, and CPU hotplug/idle initialization coverage.
