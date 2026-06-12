# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/trace.h

## Purpose
This header defines the nVHE remote tracing frontend: event-record emission helpers, vCPU PID extraction, and no-op stubs when EL2 tracing is disabled.

## Important APIs/Data Structures
- `__tracing_get_vcpu_pid()` resolves the current running vCPU PID from the host context.
- The `HYP_EVENT(...)` macro expands to per-event `trace_<name>()` functions when tracing is enabled.
- Declares tracing control APIs such as `__tracing_load()`, `__tracing_enable()`, `__tracing_swap_reader()`, `__tracing_update_clock()`, `__tracing_reset()`, and `__tracing_enable_event()`.

## Control Flow
- Enabled builds reserve a remote-event buffer entry, fill its ID and payload, and commit it only if the event's atomic enable bit is set.
- Disabled builds compile all event emission and control calls into inert stubs.

## Dependencies
- Uses `linux/trace_remote_event.h` and hyp trace event definitions from `asm/kvm_hyptrace.h`.

## Integration Points
- `define_events.h` supplies the linker-visible event ID objects.
- `nvhe/events.c` implements per-event enablement, and `nvhe/clock.c` provides timestamps for tracing.

## Risks
- Event structure formats must stay aligned with the remote-event readers.
- The tracing path intentionally dereferences current host context state; misuse outside a valid hyp context could yield bogus metadata.

## Test/Build Signals
- Configuration-gated stubs reduce build/link complexity when tracing is off.
- Runtime validation depends on successful event capture and reader-side decoding.
