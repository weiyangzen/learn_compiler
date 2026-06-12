# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/psoc_timestamp_regs.h

## Purpose
This header maps a pSOC timestamp counter block. The register naming resembles an ARM generic timer/counter frame that exposes control, status, current count, frequency ID, and identification registers.

## Important APIs/Data Structures
The interface is small: `CNTCR` for control, `CNTSR` for status, `CNTCVL` and `CNTCVU` for the live counter value split across low and high words, `CNTFID0` for the advertised counter frequency, and trailing `PIDR*` and `CIDR*` identification registers.

## Control Flow
The implied flow is simple. Initialization code may enable the counter through `CNTCR`, consumers read low/high counter words in a stable sequence to obtain timestamps, and debug or discovery code can read frequency and ID registers to confirm that the timer block matches expectations.

## Dependencies
This block depends on a running reference clock and on any software consumers that need a monotonic hardware timestamp. Since only addresses are present, interpretation of control/status bits depends on external timer documentation or existing code.

## Integration Points
The timestamp counter likely feeds profiling, timeout calibration, tracing, or synchronization code within the pSOC and host-driver ecosystem. The split counter-value registers are especially relevant to code that correlates device-side events with host-visible timelines.

## Risks
The key risk is incorrect read sequencing of the split high/low counter words, which can produce torn timestamps. Another risk is assuming the frequency is fixed without consulting `CNTFID0`, especially if different platform revisions program the counter differently.

## Test/Build Signals
Build-time signal is trivial macro availability. Runtime checks include monotonic counter progress, stable high/low read logic across rollover boundaries, and a frequency ID that matches the timing assumptions used by profiling or timeout code.
