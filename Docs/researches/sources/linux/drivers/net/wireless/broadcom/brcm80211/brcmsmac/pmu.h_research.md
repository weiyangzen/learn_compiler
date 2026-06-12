# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pmu.h

## Purpose
This header exposes brcmsmac PMU helper functions for power-up timing and ALP clock measurement.

## Important APIs/Data Structures
It declares `si_pmu_fast_pwrup_delay(struct si_pub *sih)` and `si_pmu_measure_alpclk(struct si_pub *sih)`. The only direct dependency is `types.h`, which forward-declares `struct si_pub`.

## Control Flow
There is no runtime flow in this header. Callers pass an SI handle to the implementation and receive either a transition delay or measured ALP clock value.

## Dependencies
The implementation behind these declarations depends on chipcommon PMU registers and AI/BCMA helpers. This header keeps those dependencies out of callers that only need the function prototypes.

## Integration Points
Silicon initialization, clock setup, and low-level power-management paths include this header to query PMU behavior for the current chip.

## Risks
The function names expose `si_pub` rather than a more specific PMU object, so callers must ensure the SI handle is initialized far enough for chip and chipcommon access. A zero ALP measurement is a valid failure/unsupported signal and must not be mistaken for a real frequency.

## Test/Build Signals
Compile any PMU callers with this header and validate that the matching `pmu.c` object is linked. Runtime validation belongs to `pmu.c` hardware paths.
