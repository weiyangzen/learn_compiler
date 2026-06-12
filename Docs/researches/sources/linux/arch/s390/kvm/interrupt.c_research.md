# Research: sources/linux/arch/s390/kvm/interrupt.c

## Purpose

This file implements interrupt queuing, prioritization, injection, delivery, and retrieval for s390 KVM guests. It bridges host-originated events and guest-visible interruption state across three broad classes:

- Per-vCPU local interrupts such as program checks, SIGP stop/restart, external calls, emergency signals, prefix changes, and timer interrupts.
- VM-wide floating interrupts such as I/O, service, virtio, pfault-done, and floating machine checks.
- Adapter-interrupt virtualization through GISA/GIB, including guest interruption subclass masking and host alert handling.

Operationally, the file is the interrupt controller for the s390 KVM backend: callers enqueue events through `kvm_s390_inject_vcpu()` or `kvm_s390_inject_vm()`, the run loop asks `kvm_s390_deliver_pending_interrupts()` to materialize deliverable events into guest lowcore or protected-virtualization interception fields, and user space can serialize or restore interrupt state through the FLIC device and irq-state helpers.

## Important APIs and data structures

### Core interrupt state

- `struct kvm_s390_local_interrupt`
  Holds per-vCPU pending bits, SIGP emergency bitmap, and payload unions for local interrupt types. Protected by `li->lock`.
- `struct kvm_s390_float_interrupt`
  Holds VM-wide pending bits, masks, per-ISC linked lists, counters, service-signal state, machine-check aggregation, and AIS mode state. Protected primarily by `fi->lock`, with `ais_lock` for adapter interrupt suppression modes.
- `struct kvm_s390_gisa_interrupt`
  Wraps the guest interruption subchannel area state: `origin`, alert mask/reference counts, timer, and `kicked_mask` used to wake idle VCPUs for adapter interrupts.
- `struct kvm_s390_interrupt_info`
  Heap-allocated node used for queued floating interrupts; payload is interpreted as ext, I/O, or machine-check data.
- `struct kvm_s390_irq`
  Serialized user/kernel interrupt representation used for vCPU-local injection and save/restore interfaces.

### Delivery helpers

- `deliverable_irqs(struct kvm_vcpu *vcpu)`
  Computes the currently deliverable interrupt bitmask after applying PSW masks, control-register subclass masks, protected-guest constraints, and machine-check CR14 filtering.
- `kvm_s390_deliver_pending_interrupts(struct kvm_vcpu *vcpu)`
  Main delivery loop. Recomputes timer-derived pending bits, repeatedly selects the highest-priority deliverable bit, dispatches to a type-specific `__deliver_*()` routine, and then refreshes intercept indicators for non-deliverable pending events.
- Type-specific delivery routines:
  `__deliver_io`, `__deliver_machine_check`, `__deliver_prog`, `__deliver_external_call`, `__deliver_emergency_signal`, `__deliver_ckc`, `__deliver_cpu_timer`, `__deliver_restart`, `__deliver_set_prefix`, `__deliver_pfault_init`, `__deliver_service`, `__deliver_service_ev`, `__deliver_pfault_done`, `__deliver_virtio`.

### Injection helpers

- `kvm_s390_inject_vcpu(struct kvm_vcpu *vcpu, struct kvm_s390_irq *irq)`
  Entry point for per-vCPU injection. Locks the local interrupt state, converts the request into pending bits/payload, and wakes the target VCPU on success.
- `kvm_s390_inject_vm(struct kvm *kvm, struct kvm_s390_interrupt *s390int)`
  Entry point for floating interrupts originating from user space or other kernel components.
- Internal injectors such as `__inject_prog`, `__inject_extcall`, `__inject_sigp_stop`, `__inject_io`, `__inject_service`, and `__inject_float_mchk` implement type-specific queuing and coalescing rules.

### GISA/GIB and adapter interrupt support

- GISA bit manipulation helpers:
  `gisa_set_iam`, `gisa_clear_ipm`, `gisa_get_ipm_or_restore_iam`, `gisa_set_ipm_gisc`, `gisa_tac_ipm_gisc`.
- VM lifecycle helpers:
  `kvm_s390_gisa_init`, `kvm_s390_gisa_enable`, `kvm_s390_gisa_disable`, `kvm_s390_gisa_destroy`, `kvm_s390_gisa_clear`.
- Host-global alert support:
  `process_gib_alert_list`, `gib_alert_irq_handler`, `kvm_s390_gib_init`, `kvm_s390_gib_destroy`.
- Guest ISC registration:
  `kvm_s390_gisc_register`, `kvm_s390_gisc_unregister`.

### FLIC device API

- `kvm_flic_ops`
  Exposes the in-kernel floating interrupt controller as a KVM device.
- `flic_get_attr`, `flic_set_attr`, `flic_has_attr`
  Support bulk retrieval/injection of floating interrupts, adapter registration/modification, AIS mode changes, and clear-IRQ operations.

## Control flow

### 1. Pending-state computation and guest delivery

The hot-path begins when the vCPU run loop calls `kvm_s390_deliver_pending_interrupts()`. That function:

1. Clears prior intercept indicators with `__reset_intercept_indicators()`.
2. Revalidates timer-derived pending bits by recomputing clock-comparator and CPU-timer expiration against the current TOD clock.
3. Calls `deliverable_irqs()` to intersect raw pending bits with the guest's PSW and control-register state.
4. Selects the highest-priority deliverable bit via `find_last_bit()`.
5. Dispatches to a matching `__deliver_*()` implementation.
6. Repeats until no deliverable interrupt remains or a guest-memory write fails.
7. Re-applies intercept indicators for events that are still pending but not currently deliverable.

This design makes the pending bitmaps the source of truth while allowing the guest’s current interrupt-mask state to suppress delivery without losing queued work.

### 2. Local versus floating interrupt handling

Local interrupts are mostly immediate bit-and-payload updates on `vcpu->arch.local_int`, usually under `li->lock`. Examples include program interrupts, restart, SIGP stop, external call, and prefix changes.

Floating interrupts use VM-level queues in `kvm->arch.float_int`. I/O interrupts are organized by ISC list, while pfault-done and virtio use dedicated queues with counter-based backpressure. Service interrupts are coalesced in place through `fi->srv_signal`, and floating repressible machine checks are OR-aggregated into `fi->mchk`.

Delivery mirrors that split:

- Local deliveries consume the local payload and clear the pending bit.
- Floating deliveries dequeue one node or consume the coalesced state under `fi->lock`, then write the resulting interruption into lowcore or PV interception fields.

### 3. Protected virtualization path

Many `__deliver_*()` functions branch on `kvm_s390_pv_cpu_is_protected(vcpu)`. Non-protected guests receive classic lowcore writes:

- old/new PSW save/restore,
- interrupt code and parameter stores,
- payload-specific lowcore fields.

Protected guests avoid direct lowcore manipulation. Instead the file populates SIE interception fields such as `iictl`, `eic`, `mcic`, `faddr`, `edc`, `subchannel_id`, or `io_int_word`, letting the Ultravisor manage the secure guest view.

`deliverable_irqs()` also limits PV guests to a single simultaneously injected non-program interrupt by masking further external, I/O, and machine-check classes while `iictl` is already occupied.

### 4. Wait-state wakeup and timers

`kvm_s390_handle_wait()` handles enabled-wait behavior. It checks:

- runnable state,
- disabled-wait cases,
- pending GISA adapter interrupts,
- timer enablement and next expiry.

If the guest can sleep, it marks the VCPU idle, arms `vcpu->arch.ckc_timer` for the earlier of clock-comparator and CPU-timer expiration, drops SRCU, halts, and resumes when kicked or timer-fired. `kvm_s390_idle_wakeup()` can re-arm the timer if TOD/monotonic skew caused an early wakeup.

### 5. Injection and wakeup path

Injection functions convert external requests into internal pending state and then wake the guest:

- `kvm_s390_inject_vcpu()` locks `li`, runs `do_inject_vcpu()`, unlocks, then calls `kvm_s390_vcpu_wakeup()`.
- `kvm_s390_inject_vm()` allocates a `kvm_s390_interrupt_info`, fills it from the generic userspace form, and passes it to `__inject_vm()`.
- `__inject_vm()` queues/coalesces by type and then calls `__floating_irq_kick()` to select a non-stopped VCPU and force either wakeup or SIE exit.

Several injectors coalesce by design:

- external calls can fail with `-EBUSY` if one is already pending,
- service interrupts merge SCCB event bits,
- machine checks OR together state,
- GISA-backed adapter interrupts may bypass the linked-list path entirely and only raise IPM bits.

### 6. GISA/GIB host alert processing

Adapter interrupts can be delivered through GISA instead of software queues. Guest-visible pending subclasses are represented in the GISA IPM. `gisa_get_ipm_or_restore_iam()` both samples pending subclasses and restores the alert mask when none are pending.

At the host level, `gib_alert_irq_handler()` responds to GIB alert interrupts. It cuts the alert list with `process_gib_alert_list()`, walks all alerted GISAs, and starts each VM’s `gisa_vcpu_kicker` timer. That timer eventually scans for an idle VCPU whose CR6 accepts one of the deliverable subclasses and wakes exactly one such VCPU via `__airqs_kick_single_vcpu()`.

This keeps adapter-interrupt delivery mostly off the central floating interrupt queues while still waking a sleeping guest promptly.

### 7. Save/restore and FLIC management

The file also supports migration-like state extraction:

- `kvm_s390_set_irq_state()` restores only local per-vCPU interrupt state and refuses to merge with existing pending local interrupts.
- `kvm_s390_get_irq_state()` serializes local pending interrupts, SIGP emergency senders, and SCA-based external-call state.
- `get_all_floating_irqs()` serializes VM-level floating queues, service state, machine-check state, and GISA adapter IPM bits.

The `kvm_flic_ops` device provides the user space control plane for floating interrupts, adapter registration, AIS mode manipulation, and retrieval of pending floating state.

## Dependencies

### Internal KVM s390 dependencies

- `kvm-s390.h` for architecture-specific state, pending-bit layout, facility helpers, and exported prototypes.
- `gaccess.h` for lowcore and guest-memory access helpers such as `put_guest_lc`, `read_guest_lc`, `write_guest_lc`, `read_guest_abs`, and `write_guest_abs`.
- `gmap.h` for guest address-space management and page access support used by adapter-indicator writes and related helpers.
- `pci.h` for zPCI adapter-event forwarding and AEN integration.
- `trace-s390.h` for tracepoints emitted on injection, delivery, AIS changes, and GISA/GIB events.

### Kernel and architecture dependencies

- SIE/SCA/ESCA state in `struct kvm_s390_sie_block` and `struct esca_block`.
- s390 lowcore layout constants such as `__LC_EXT_INT_CODE`, `__LC_IO_OLD_PSW`, and machine-check save areas.
- hrtimer APIs for wait-state and GISA wakeup timers.
- Airq/TPI/CHSC infrastructure for adapter-interrupt virtualization and GIB registration.
- `get_user_pages_remote`, `page_address`, and dirty-page marking for adapter summary/indicator bit updates tied to irq routing.

## Integration points

- vCPU run loop integration:
  `kvm_s390_deliver_pending_interrupts()`, `kvm_s390_handle_wait()`, and `kvm_s390_vcpu_has_irq()` are consumed by the run path in `kvm-s390.c`.
- VM and vCPU ioctl surface:
  userspace-visible `KVM_S390_INTERRUPT`, `KVM_S390_IRQ`, `KVM_S390_SET_IRQ_STATE`, `KVM_S390_GET_IRQ_STATE`, and FLIC device attributes ultimately terminate here.
- SIGP emulation path:
  other parts of the backend inject restart, stop, external call, emergency, and prefix events through the injection helpers in this file.
- Async page fault path:
  pfault init and done interrupts are injected from the async page-fault machinery in `kvm-s390.c`.
- PCI and adapter routing:
  zPCI/AEN code relies on adapter registration, AIS mode configuration, and GISA/GIB forwarding in this file.
- Protected virtualization:
  all interrupt delivery paths respect PV constraints and use SIE interception fields instead of lowcore when the guest is protected.

## Risks

- Concurrency sensitivity is high. Local and floating interrupt state mix spinlocks, atomic pending-bit manipulation, hrtimers, and wakeup paths; incorrect ordering would cause lost interrupts or stale intercept indicators.
- GISA state is updated with lockless compare-exchange against packed fields that combine IAM, IPM, and alert-list linkage. This is efficient but easy to break if field layout or invariants change.
- Several injection paths intentionally coalesce or reject duplicates with `-EBUSY`. Callers must understand that some interrupt types are not queue-like.
- Protected-guest delivery semantics differ materially from non-PV delivery. Any new interrupt type must preserve the "no direct lowcore access" rule and the single-inflight limitation for PV non-program interrupts.
- Queue length limits exist for floating I/O, virtio, and pfault queues. Exhaustion returns `-EBUSY`, so bursty producers can lose forward progress if they do not retry.
- Adapter interrupt routing writes directly into pinned userspace-backed pages for indicator bits. Mapping, dirty-marking, and swap-bit calculations must remain consistent with irq-routing setup or the guest-visible indicator state can drift.
- `kvm_s390_get_io_int()` explicitly documents a starvation edge case where classical I/O interrupts can dominate adapter interrupts on the same ISC for TPI-based guests.

## Test/build signals

- The file is heavily instrumented with `trace_kvm_s390_*`, `VM_EVENT`, and `VCPU_EVENT` hooks, which are strong runtime observability signals for delivery/injection order and payload correctness.
- Exported symbols `kvm_s390_gisc_register` and `kvm_s390_gisc_unregister` indicate that other kernel components depend on this file’s GISA ISC registration behavior.
- The presence of the `kvm_flic_ops` device API is a compatibility signal: user space migration and irqchip management depend on stable serialization of floating interrupt state.
- Return-value conventions provide operational signals:
  `-EBUSY` for queue/full or duplicate conditions, `-EFAULT` for guest-memory write failures, `-EINVAL` for malformed user requests, `-ENODEV` or `-ERANGE` for unsupported GISA/GISC operations.
- Build-time coupling is strong to s390 KVM headers, SIE lowcore constants, and optional PCI/AIV infrastructure, so compile coverage across different config combinations is important even though this file contains no self-tests.
