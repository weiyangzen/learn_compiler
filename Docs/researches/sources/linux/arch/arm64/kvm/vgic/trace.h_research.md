# Research: sources/linux/arch/arm64/kvm/vgic/trace.h

## Purpose
This header declares the VGIC-specific tracepoint set used to observe virtual interrupt pending-state updates.

## Important APIs/data structures
- Single trace event:
  `vgic_update_irq_pending(unsigned long vcpu_id, __u32 irq, bool level)`.
- Captured data:
  vCPU identifier, IRQ number, and asserted level/pending state.

## Control flow
- No executable logic beyond tracepoint field capture and formatting.
- At runtime, VGIC code emits this event when updating IRQ pending state so tracing tools can correlate virtual interrupt delivery with vCPU activity.

## Dependencies
- `linux/tracepoint.h`.
- Standard Linux trace-event generation with `TRACE_INCLUDE_PATH ../../arch/arm64/kvm/vgic`.

## Integration points
- Included by VGIC sources that want local interrupt-state tracepoints.
- Complements broader `kvm_irq_line` tracing by focusing on internal VGIC pending transitions rather than only external injection requests.

## Risks
- Minimal direct risk, but trace include path changes can break generation.
- Narrow trace coverage means users may incorrectly assume all VGIC transitions are visible if they only enable this event.

## Test/build signals
- Build signal: tracepoint generation must resolve the relative include path correctly.
- Runtime signal: `tracefs` can confirm whether specific virtual IRQs are being marked pending on the expected vCPU.
