# Research: sources/linux/arch/powerpc/kvm/book3s_hv_rm_xics.c

## Purpose
This file implements real-mode XICS interrupt controller handling for Book3S HV guests. It manages ICP/ICS state transitions for interrupt delivery, IPIs, CPPR updates, EOIs, resend handling, and PCI passthrough interrupts, while also providing a bridge from real-mode requests to host-mode kick actions when a target vCPU is not currently running.

## Important APIs/Data Structures
- `xics_rm_h_xirr()`, `xics_rm_h_xirr_x()`: real-mode accept-interrupt handlers for H_XIRR variants.
- `xics_rm_h_ipi()`: set-MFRR / guest IPI path.
- `xics_rm_h_cppr()`: guest priority update path.
- `xics_rm_h_eoi()`: end-of-interrupt handling.
- `icp_rm_try_update()`: atomic updater for `union kvmppc_icp_state`, including interrupt-output side effects.
- `icp_rm_deliver_irq()`: central delivery/resend/rejection engine from an ICS source to an ICP target.
- `icp_rm_down_cppr()`: combined CPPR-lowering and resend/IPI reevaluation path.
- `kvmppc_deliver_irq_passthru()`: direct passthrough/MSI delivery plus EOI handling in real mode.
- `struct kvmppc_xics`, `struct kvmppc_icp`, `struct kvmppc_ics`, and `struct ics_irq_state`: the core guest interrupt-controller state.
- `h_ipi_redirect` and `kvm_irq_bypass`: exported tunables controlling host-core redirection and bypass behavior.

## Control Flow
- Delivery starts in `icp_rm_deliver_irq()`: find the source ICS and target ICP, lock the ICS entry, clear resend state, reject masked interrupts into `masked_pending`, and try atomic delivery through `icp_rm_try_to_deliver()`.
- If a different interrupt gets rejected during delivery, the function loops and attempts to redeliver that rejected interrupt.
- If delivery fails, the code marks resend state both in the ICS entry and the target ICP resend bitmap, then retries if the atomic state transition raced with resend clearing.
- `xics_rm_h_xirr()` clears the guest external-interrupt signal, atomically consumes the pending XISR/priority pair, and returns it through guest registers.
- `xics_rm_h_ipi()` updates MFRR, possibly replaces an existing pending interrupt with `XICS_IPI`, handles any rejection/resend follow-up, and may kick a sleeping/off-core target vCPU.
- `xics_rm_h_cppr()` distinguishes CPPR raise vs lower. Lowering is delegated to `icp_rm_down_cppr()`; raising may reject the current pending interrupt and force re-delivery.
- `xics_rm_h_eoi()` lowers CPPR via `icp_rm_down_cppr()`, then calls `ics_rm_eoi()` for non-IPI interrupts to manage PQ bits, resend behavior, ack notifiers, and passthrough affinity cleanup.
- When a target vCPU is not loaded, `icp_rm_set_vcpu_irq()` either redirects work to an available host core via `rm_core` messaging or records a too-hard action for later host-mode processing.

## Dependencies
- XICS core structures and helpers from `book3s_xics.h` and platform headers.
- Real-mode-safe SMP/IPI facilities and OPAL interrupt/EOI helpers.
- KVM host real-mode operations table (`kvmppc_host_rm_ops_hv`) for deferred host-core actions.
- IRQ descriptor/statistics interfaces for passthrough/MSI accounting.

## Integration Points
- Invoked from real-mode hypercall handling and interrupt exit paths when XICS is configured in real mode.
- Cooperates with host-mode code through `rm_action`, host-core messaging, and EOI/irq-ack notifier callbacks.
- Integrates with PCI passthrough via `kvmppc_deliver_irq_passthru()` and OPAL MSI affinity programming.
- Uses `vcpu->arch.pending_exceptions` and LPCR MER manipulation to surface guest external-interrupt state.

## Risks
- ICP/ICS semantics are encoded as lockless atomic state machines plus ICS spinlocks. Small changes can break resend, rejection, or interrupt-output guarantees.
- Too-hard fallback handling is mixed into normal paths; missing a fallback condition can strand a wakeup or notifier.
- Passthrough IRQ delivery performs real-mode IRQ accounting and OPAL EOI, so ordering and affinity updates matter for both correctness and performance.
- Host-core redirect logic assumes careful synchronization between `rm_state`, `rm_data`, and the IPI handler.

## Test/Build Signals
- Compile-time signal: only relevant with XICS support enabled.
- Functional signal: guest H_XIRR/H_IPI/H_CPPR/H_EOI behavior, resend-heavy workloads, and passthrough MSI delivery should complete without spurious `H_TOO_HARD` escalation.
- Regression signal: lost interrupts, repeated resend storms, stuck MER bits, or failed passthrough EOI handling point directly at this file.
