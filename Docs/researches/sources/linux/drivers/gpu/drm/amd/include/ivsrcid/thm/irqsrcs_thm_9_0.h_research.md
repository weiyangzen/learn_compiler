# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/thm/irqsrcs_thm_9_0.h

## Purpose
This header names thermal interrupt source IDs for THM 9.0. It records the low-to-high and high-to-low digital thermal threshold interrupts used by AMDGPU thermal handling.

## Important APIs/Data Structures
The file exports two macros: `THM_9_0__SRCID__THM_DIG_THERM_L2H` with value `0`, and `THM_9_0__SRCID__THM_DIG_THERM_H2L` with value `1`. The comments tie them to `ASIC_TEMP` crossing `CG_THERMAL_INT` high and low thresholds.

## Control Flow
No executable control flow exists here. At runtime, thermal hardware raises an interrupt when temperature crosses configured thresholds; interrupt decoding code can use these macros to distinguish rising and falling threshold events.

## Dependencies
The file has only an include guard and no external includes.

## Integration Points
The definitions integrate with thermal interrupt enablement, temperature-threshold policy, throttling, logging, and recovery paths that need to distinguish over-threshold and back-under-threshold transitions.

## Risks
The values are small and easy to confuse with local enum indexes in consumer code. If the high and low threshold source IDs are swapped, thermal policy could miss over-temperature transitions or clear them too early.

## Test/Build Signals
Compilation covers macro availability. Runtime test signals would come from thermal threshold interrupt testing, where induced or simulated crossings produce source IDs `0` and `1` and the driver applies the expected thermal state transitions.
