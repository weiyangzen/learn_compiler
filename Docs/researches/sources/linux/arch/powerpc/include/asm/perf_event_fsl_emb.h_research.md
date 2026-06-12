# Research: sources/linux/arch/powerpc/include/asm/perf_event_fsl_emb.h

## Purpose
Defines the PowerPC Freescale embedded PMU description structure and event-flag conventions.

## Important APIs/data structures
- `MAX_HWEVENTS` fixes the embedded PMU counter ceiling at six.
- `FSL_EMB_EVENT_VALID`, `FSL_EMB_EVENT_RESTRICTED`, `FSL_EMB_EVENT_THRESHMUL`, and `FSL_EMB_EVENT_THRESH` classify event encodings.
- `struct fsl_emb_pmu` describes counter count, restricted-counter range, event translation, generic/cache event maps, and registration.
- `register_fsl_emb_pmu()` installs an embedded PMU backend.

## Control flow
Platform PMU code fills an `fsl_emb_pmu` descriptor, translates event ids through `xlate_event()`, and registers the backend so perf can validate and schedule events.

## Dependencies
Depends on Linux types and `asm/hw_irq.h`.

## Integration points
Included by `asm/perf_event.h` when Freescale embedded perf support is enabled.

## Risks
Restricted-event accounting is intentionally simple. If a PMU needs richer constraints than contiguous low counters, this interface can under-describe the hardware.

## Test/build signals
Signals include Freescale embedded perf builds and runtime registration/scheduling of restricted and unrestricted PMU events.
