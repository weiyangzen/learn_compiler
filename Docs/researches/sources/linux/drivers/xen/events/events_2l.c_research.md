# Research: sources/linux/drivers/xen/events/events_2l.c

## Purpose
`events_2l.c` implements Xen event channels using the classic two-level bitmap ABI. It supplies the event-channel operation table used to mask, unmask, bind, scan, and debug event channels.

## Important APIs/data structures
The file defines per-CPU `cpu_evtchn_mask` arrays, scan cursors `current_word_idx` and `current_bit_idx`, and a static `evtchn_ops_2l` table. Operations include max/nr channel reporting, remove, bind_to_cpu, clear/set/is_pending, mask, unmask, handle_events, resume, and per-CPU deinit. `xen_evtchn_2l_init()` installs the ops.

## Control flow
Binding updates per-CPU masks. Mask/pending operations manipulate `shared_info->evtchn_mask` and `evtchn_pending` with Xen-safe bitops. Unmask either clears the local mask and synthesizes an upcall if a local pending event exists, or uses `EVTCHNOP_unmask` for non-local/HVM slow paths. Event handling prioritizes the timer VIRQ, atomically exchanges `evtchn_pending_sel`, scans pending words and bits from rotating cursors for fairness, and dispatches each port through `handle_irq_for_port()`. Resume and CPU deinit clear per-CPU masks.

## Dependencies
It depends on Xen shared info and vcpu info structures, event-channel hypercalls, IRQ core dispatch, `events_internal.h`, Xen-safe sync bitops, per-CPU variables, and domain-type helpers.

## Integration points
The base Xen events layer calls `xen_evtchn_2l_init()` when the hypervisor selects the 2-level ABI. IRQ binding code uses the installed `evtchn_ops`. Debug interrupt support prints shared and per-CPU pending/mask state.

## Risks
Bit-width handling is subtle because `xen_ulong_t` can differ from C `unsigned long`; the code deliberately uses bitops that accept explicit sizes. Unmask races require write barriers and careful pending checks. The rotating scan cursor must not skip persistent events. HVM domains need hypercall unmask for pending events because local irq-enable semantics differ.

## Test/build signals
Build as part of Xen events. Runtime tests should exercise event bind/migration/removal, local and remote unmask, pending event resend, timer VIRQ priority, CPU hotplug deinit, suspend/resume, HVM and PV guests, and debug interrupt output under active event load.
