# Research: sources/linux/arch/arm64/include/asm/kvm_define_hypevents.h

## Purpose
Bridges arm64 KVM hypervisor event declarations into the generic remote-event tracing generator by mapping `HYP_EVENT` descriptions onto `REMOTE_EVENT` definitions for the `_hyp_events` section.

## Important APIs/Data Structures
The key interface is the macro layer: `REMOTE_EVENT_INCLUDE_FILE`, `REMOTE_EVENT_SECTION`, `HE_STRUCT`, `HE_PRINTK`, `he_field`, and the `HYP_EVENT()` remapping that expands each event into a remote-event record, followed by inclusion of `trace/define_remote_events.h`.

## Control Flow
Control flow is purely preprocessor based. The header sets up remapping macros, includes the event-description header specified by `REMOTE_EVENT_INCLUDE_FILE`, and lets the generic tracing infrastructure instantiate concrete metadata for each `HYP_EVENT` entry into the hypervisor event section.

## Dependencies
Depends on `kvm_hypevents.h` for the actual event list and on generic trace remote-event support in `trace/define_remote_events.h`.

## Integration Points
Used during build-time generation of KVM hypervisor trace metadata. It is the glue layer that lets shared event descriptions be consumed by the tracing subsystem without duplicating per-event boilerplate.

## Risks
Small macro mismatches here can silently generate malformed event metadata or put it into the wrong linker section, leaving hypervisor tracing partially or wholly unusable.

## Test/Build Signals
Signals are clean preprocessing/compilation of tracing-enabled KVM builds and runtime visibility of the expected remote-event descriptors for hyp tracing.
