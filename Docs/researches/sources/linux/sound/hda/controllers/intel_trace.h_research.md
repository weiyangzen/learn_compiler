# Research: sources/linux/sound/hda/controllers/intel_trace.h

## Purpose
This header defines tracepoints for Intel HD-audio controller power-management transitions. It provides lightweight visibility into system suspend/resume and runtime suspend/resume events keyed by controller/card index.

## Important APIs/Data Structures
- `TRACE_SYSTEM hda_intel` names the trace subsystem.
- `DECLARE_EVENT_CLASS(hda_pm, TP_PROTO(struct azx *chip), ...)` defines a shared event layout containing `dev_index`.
- `DEFINE_EVENT()` instantiates `azx_suspend`, `azx_resume`, `azx_runtime_suspend`, and `azx_runtime_resume`.
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE intel_trace` support local include generation when `intel.c` defines `CREATE_TRACE_POINTS`.

## Control Flow
The header is consumed by trace infrastructure. `intel.c` includes it after `CREATE_TRACE_POINTS`, generating tracepoint definitions, and calls the resulting trace hooks in PM callbacks after suspend or resume operations.

## Dependencies
It depends on Linux tracepoint infrastructure and the `struct azx` definition being visible to the including C file. The Makefile provides `-I$(src)` for `intel.o` so `trace/define_trace.h` can re-include this local header.

## Integration Points
The tracepoints integrate directly with `azx_suspend()`, `azx_resume()`, `azx_runtime_suspend()`, and `azx_runtime_resume()` in `intel.c`. Userspace tracing tools can subscribe to the `hda_intel` events to correlate audio controller PM transitions with audio glitches or display-power issues.

## Risks
Trace headers are sensitive to include guards and include paths; changing `TRACE_INCLUDE_PATH` or the Makefile flag can break trace generation. The event records only `dev_index`, so it is useful for card correlation but not sufficient to identify PCI IDs or PM failure reasons.

## Test/Build Signals
Build success with `CREATE_TRACE_POINTS` in `intel.c` verifies trace generation. Runtime signals are visible under kernel tracing as `hda_intel:azx_suspend`, `hda_intel:azx_resume`, `hda_intel:azx_runtime_suspend`, and `hda_intel:azx_runtime_resume` events.
