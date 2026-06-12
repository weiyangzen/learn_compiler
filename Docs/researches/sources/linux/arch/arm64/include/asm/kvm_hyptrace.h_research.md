# Research: sources/linux/arch/arm64/include/asm/kvm_hyptrace.h

## Purpose
Declares the metadata structures and linker-range symbols used to expose KVM hypervisor trace buffers and event descriptor tables to the host side.

## Important APIs/Data Structures
Key structures are `struct hyp_trace_desc` and `struct hyp_event_id`; key symbols are `__hyp_events_start/end` and `__hyp_event_ids_start/end`.

## Control Flow
There is no executable flow here. The header defines how the hypervisor describes its backing pages and ring-buffer descriptor to the host, and how event IDs with enable bits are laid out in dedicated linker sections so the tracing control path can iterate them.

## Dependencies
Depends on `linux/ring_buffer.h` for `struct trace_buffer_desc`, on the remote-event type definitions, and on linker script support that emits the start/end symbols.

## Integration Points
Used by KVM tracing setup, event-enablement code, and host-side readers that need to find the hypervisor trace buffer and enumerate available events.

## Risks
Because these are ABI-like structures crossing the host/hyp boundary, layout changes can break trace collection or event enablement without obvious compiler errors.

## Test/Build Signals
Signals are successful tracing buffer setup and correct enumeration of hyp events from the exported section ranges.
