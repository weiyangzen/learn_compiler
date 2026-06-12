# Research: sources/linux/arch/powerpc/kvm/book3s_xics.c

## Purpose
This file implements the XICS interrupt controller backend for Book3S KVM guests. It models interrupt source controllers (ICS), interrupt presentation controllers (ICP), guest XICS hypercalls, device attributes for IRQ source state, debugfs inspection, and vCPU/controller wiring.

## Important APIs/Data Structures
- Interrupt source handling:
  - `ics_deliver_irq()`
  - `ics_check_resend()`
  - `write_xive()`
  - `kvmppc_xics_set_xive()`, `get_xive()`, `int_on()`, `int_off()`
- Interrupt presentation handling:
  - `icp_try_update()`
  - `icp_try_to_deliver()`
  - `icp_deliver_irq()`
  - `icp_down_cppr()`
- Hypercall handlers:
  - `kvmppc_xics_hcall()`
  - `kvmppc_xics_rm_complete()`
  - internal handlers for `H_XIRR`, `H_CPPR`, `H_EOI`, `H_IPI`, `H_IPOLL`
- Device/vCPU lifecycle:
  - `kvmppc_xics_create()`
  - `kvmppc_xics_connect_vcpu()`
  - `kvmppc_xics_free_icp()`
  - `kvmppc_xics_release()`
- State save/restore and irq-source attrs:
  - `kvmppc_xics_get_icp()`, `set_icp()`
  - `xics_get_source()`, `xics_set_source()`

## Control Flow
- IRQ injection:
  - `kvmppc_xics_set_irq()` calls `ics_deliver_irq()`.
  - `ics_deliver_irq()` updates the source PQ bits depending on MSI/LSI semantics and, when an interrupt becomes presented, calls `icp_deliver_irq()`.
  - `icp_deliver_irq()` locks the source, looks up the destination ICP, attempts atomic delivery with `icp_try_to_deliver()`, and either rejects/resends or marks the source/ICP for resend tracking.
- Guest hypercalls:
  - `H_XIRR` dequeues the currently pending external interrupt from the ICP and returns XIRR.
  - `H_CPPR` raises or lowers CPPR, possibly rejecting current interrupts or triggering resend scans.
  - `H_EOI` updates CPPR and notifies the source side to re-present queued/level interrupts.
  - `H_IPI` updates MFRR and may replace a pending interrupt with the IPI pseudo-source.
  - `H_IPOLL` snapshots current ICP state without consuming it.
- Device configuration:
  - userspace creates the device, connects vCPUs to server numbers, and uses device attributes to set/get per-source state.
  - `xics_set_source()` lazily creates ICS blocks, installs source routing/priority/flags, and can immediately present a pending interrupt.
- Real-mode integration:
  - `kvmppc_xics_hcall()` can complete work deferred from HV real-mode handlers through `kvmppc_xics_rm_complete()`.

## Dependencies
- Depends on shared XICS definitions from `book3s_xics.h`.
- Uses KVM device APIs, debugfs, seq_file, spin/arch_spin locks, atomic cmpxchg64, and per-vCPU iteration.
- Uses Book3S interrupt queue/kick helpers:
  - `kvmppc_book3s_queue_irqprio()`
  - `kvmppc_book3s_dequeue_irqprio()`
  - `kvmppc_fast_vcpu_kick()`
  - `kvm_notify_acked_irq()`
- Integrates with HV real-mode support when available.

## Integration Points
- Serves both PR and HV guests through shared XICS semantics, with PR guests reaching it via PAPR hypercalls and RTAS helpers.
- The RTAS layer calls `kvmppc_xics_set_xive/get_xive/int_on/int_off`.
- Userspace saves/restores interrupt-controller state through the XICS KVM device attribute API and one-reg ICP state accessors.
- Exported helpers `kvmppc_xics_set_mapped()` and `clr_mapped()` tie passthrough host IRQ metadata into source state.

## Risks
- The file itself documents scaling concerns: server lookup is linear across vCPUs, resend scans are linear across ICS blocks and source arrays, and ICS locking is coarse.
- Correctness hinges on subtle interplay between source `pq_state`, `resend`, `masked_pending`, and atomic ICP state updates; races are carefully handled but nontrivial.
- Real-mode deferred actions (`rm_action`, `rm_kick_target`, `rm_resend_icp`, `rm_eoied_irq`) create an extra state machine that must stay consistent with the virtual-mode completion path.
- Source save/restore and ICP save/restore expect userspace to restore consistent state across both layers; partial restore can leave pending/rejected interrupt state mismatched.

## Test/Build Signals
- Build behavior depends on `CONFIG_KVM_XICS` and, for some paths, HV-capable CPU features.
- Debugfs output via `xics_debug_show()` is the main runtime introspection tool for ICP/ICS state, resend counters, and passthrough mappings.
- Functional validation includes correct delivery/rejection/resend behavior for MSI and LSI interrupts, working PAPR/RTAS XICS hypercalls, stable ICP save/restore, and correct vCPU wakeups on interrupt delivery.
