# Research: sources/linux/arch/loongarch/kvm/interrupt.c

## Purpose
This file translates pending virtual interrupts and exceptions stored in a vCPU structure into live guest-visible CSR state before guest entry. It is the last stage between software bookkeeping and architectural delivery.

## Important APIs/Data Structures
Key functions are `kvm_deliver_intr()`, `kvm_pending_timer()`, and `kvm_deliver_exception()`, with internal helpers `kvm_irq_deliver()`, `kvm_irq_clear()`, and `_kvm_deliver_exception()`. The logic uses `vcpu->arch.irq_pending`, `irq_clear`, `exception_pending`, `esubcode`, and guest CSR accessors.

## Control Flow
`kvm_deliver_intr()` first services queued clears and then queued sets by iterating bitmap priorities. Depending on priority it updates `ESTAT`, `GINTC`, or invokes `dmsintc_inject_irq()` for AVEC delivery. `kvm_deliver_exception()` injects at most one pending exception, saving current mode into `PRMD`, updating `BADV`/`BADI`/`ERA`, encoding the exception code in `ESTAT`, and redirecting the guest PC to the computed exception vector.

## Dependencies
It depends on LoongArch CSR helpers, the DMSINTC backend for message interrupts, and the vCPU state produced by exit handling and device models. The mapping from internal priority indices to architecture interrupt bits is encoded locally in `priority_to_irq[]`.

## Integration Points
`vcpu.c` calls `kvm_deliver_intr()` and `kvm_deliver_exception()` during `kvm_pre_enter_guest()`. Timer injection from `timer.c`, line injection from irqchip code, and exception queuing from `exit.c` all converge on this file.

## Risks
Ordering matters because exceptions and interrupts can be pending together; this code assumes hardware will prioritize the injected exception after both states are prepared. Timer delivery has special TVAL rollover handling, so incorrect ESTAT updates can create duplicate or lost timer interrupts.

## Test/Build Signals
The main validation point is guest-visible interrupt/exception behavior during entry. `kvm_pending_timer()` is also consumed elsewhere as a quick signal for runnable/timer state.
