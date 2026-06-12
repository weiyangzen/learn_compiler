# Research: sources/linux/arch/x86/include/asm/xen/events.h

## Purpose
Defines the small x86-side interface for Xen event delivery, including Xen-specific IPI vector enumeration and helper predicates for IRQ state and event-channel rebinding.

## Important APIs/Data Structures
Key items are `enum ipi_vector` with Xen reschedule/call-function/IRQ-work/NMI vectors, `xen_irqs_disabled()`, `xchg_xen_ulong`, `xen_support_evtchn_rebind()`, and exported booleans `xen_have_vector_callback` and `xen_percpu_upcall`.

## Control Flow
The only inline control flow checks whether interrupt flags in `pt_regs` indicate disabled IRQs and whether Xen HVM guests have a vector callback path, which determines if event channels can be rebound away from vCPU0. The rest of the behavior is delegated to Xen core code.

## Dependencies
Includes `<xen/xen.h>` for domain-type helpers and relies on `pt_regs` flag layout plus x86 `xchg()` semantics. It is tightly coupled to Xen event-channel and IPI plumbing elsewhere in the arch/x86 Xen backend.

## Integration Points
Serves as a thin bridge from generic Xen event handling to x86 interrupt-state conventions. It influences SMP IPI routing and whether event channels stay pinned to the bootstrap vCPU in PCI-interrupt delivery mode.

## Risks
A wrong rebind decision can strand interrupts on the wrong vCPU. The IRQ-disabled helper assumes the x86 register frame and raw flags helper stay aligned with calling code.

## Test/Build Signals
Build signal is inclusion by Xen event code. Runtime signal is correct interrupt delivery under Xen, especially for HVM guests using vector callbacks and per-CPU upcalls.
