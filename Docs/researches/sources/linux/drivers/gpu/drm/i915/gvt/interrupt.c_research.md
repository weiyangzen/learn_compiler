# Research: sources/linux/drivers/gpu/drm/i915/gvt/interrupt.c

## Purpose
This file implements virtual interrupt emulation for i915 GVT vGPUs. It maps GVT events to virtual interrupt register groups, emulates guest writes to IMR/IER/IIR/master IRQ registers, propagates downstream interrupt state into upstream groups, and injects virtual MSI notifications through the vGPU's eventfd trigger.

## Important APIs/Data Structures
- `struct intel_gvt_irq_info` describes one interrupt register group, including its base ISR register, bit-to-event map, group id, downstream bitmap, and upstream flag.
- `struct intel_gvt_irq_map` connects a downstream group and bitmask to an upstream group bit.
- `intel_vgpu_reg_imr_handler()`, `intel_vgpu_reg_ier_handler()`, `intel_vgpu_reg_iir_handler()`, and `intel_vgpu_reg_master_irq_handler()` are MMIO write handlers installed by `handlers.c`.
- `intel_vgpu_trigger_virtual_event()` is the public event-injection entry point for display, command, AUX, and other virtual events.
- `intel_gvt_init_irq()` initializes the GEN8+ IRQ model, event table, and upstream mapping.

## Control Flow
Initialization chooses the GEN8 IRQ ops, points `irq_map` at `gen8_irq_map`, assigns default event handlers, registers group descriptors, maps event bits into groups, and records upstream relationships. When a guest writes IMR, IER, IIR, or `GEN8_MASTER_IRQ`, the matching handler updates virtual MMIO state and rechecks pending interrupts. IER and IIR writes also call `update_upstream_irq()` for groups that feed parent groups.

For device-generated events, `intel_vgpu_trigger_virtual_event()` fetches the event's virtual handler, propagates the event into the correct virtual IIR bit if not masked, and checks pending IRQ state. GEN8 pending checks require `GEN8_MASTER_IRQ_CONTROL`, update upstream groups for pending child groups, and call `inject_virtual_interrupt()` when master pending bits are visible. MSI injection reads the guest MSI capability from virtual config space and signals `vgpu->msi_trigger` only when the vGPU is attached and MSI is enabled.

## Dependencies
The implementation depends on `eventfd`, i915 interrupt/display register definitions, GVT state in `gvt.h`, virtual MMIO access macros, and tracepoints from `trace.h`. It is driven by MMIO handlers registered in `handlers.c` and by event callers in display, command submission, AUX, and other GVT paths.

## Integration Points
- `handlers.c` routes guest writes to IRQ control registers into this file's handlers.
- Display and command-emulation code call `intel_vgpu_trigger_virtual_event()` with values from `enum intel_gvt_event_type`.
- `kvmgt.c` provides the VFIO MSI eventfd path consumed by `inject_virtual_interrupt()`.
- Virtual register state is stored in the vGPU MMIO buffer managed by `mmio.c`.

## Risks
Incorrect event-to-bit mappings can drop guest interrupts or deliver the wrong source. Upstream propagation relies on matching child masks and parent groups; stale parent bits can cause interrupt storms while missing bits can hang guest waits. MSI injection intentionally returns quietly when the vGPU is not attached or eventfd setup is absent, so lifecycle ordering must be correct. GEN8+ assumptions are baked into init, making support for other interrupt layouts a table/ops change rather than a small local edit.

## Test/Build Signals
Build coverage should catch register macro and enum mismatches. Runtime signals include `trace_write_ir`, `trace_propagate_event`, `trace_inject_msi`, and one-time IRQ debug messages. Functional validation should exercise guest IMR/IER/IIR writes, vblank and flip events, AUX events, command completion events, MSI enable/disable, and attach/detach transitions.
