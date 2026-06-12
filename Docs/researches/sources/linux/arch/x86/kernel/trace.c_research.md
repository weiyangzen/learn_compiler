# Research: sources/linux/arch/x86/kernel/trace.c

## Purpose
Registers and unregisters x86-specific APIC/IRQ tracepoints for the `osnoise` tracer so interrupt noise can be attributed to architecture-specific vectors.

## Important APIs and Data Structures
- `osnoise_arch_register()` is the setup entry point.
- `osnoise_arch_unregister()` tears registrations down.
- `trace_intel_irq_entry()` and `trace_intel_irq_exit()` adapt raw vector events into `osnoise` hooks.
- Uses many tracepoint registration APIs such as `register_trace_local_timer_entry()` and `register_trace_call_function_exit()`.

## Control Flow
Registration proceeds incrementally through each supported tracepoint pair: local timer, optional thermal and machine-check vectors, SMP call-function/reschedule vectors, IRQ work, platform IPI, error APIC, and spurious APIC. Each failure jumps to a staged unwind path that unregisters all previously installed tracepoints in reverse order and returns `-EINVAL`. Unregistration assumes a fully registered state and removes the same tracepoints in a straightforward reverse grouping.

## Dependencies
Depends on the tracepoint definitions for x86 IRQ vectors, the generic tracing framework, `osnoise` support, and configuration options such as local APIC, SMP, IRQ work, and machine-check vector support.

## Integration Points
This is the x86 backend for the `osnoise` tracer. It allows generic latency/noise tooling to see APIC-local sources that matter on x86 systems.

## Risks
The main risk is registration imbalance: missing an unwind step or unregistering an unregistered tracepoint would destabilize tracing setup. The heavy use of `#ifdef` gates means configuration-specific paths must stay symmetric.

## Test/Build Signals
Signals include successful `osnoise` tracer startup on x86 and visible attribution of timer/IPI-related noise sources. Build/runtime coverage depends on `CONFIG_OSNOISE_TRACER`, `CONFIG_X86_LOCAL_APIC`, and the optional vector-specific configs.
