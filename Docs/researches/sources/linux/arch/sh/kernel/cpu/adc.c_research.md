# Research: sources/linux/arch/sh/kernel/cpu/adc.c

## Purpose
Implements a minimal single-shot interface to the on-chip SH ADC by programming the ADC control/status registers directly.

## Important APIs/Data Structures
- Function `adc_single()`.
- Export `EXPORT_SYMBOL(adc_single);`.

## Control Flow
The lone path validates the channel, programs `ADCSR` to start a conversion, busy-waits until `ADCSR_ADF` is set, clears the completion bits, and returns the sampled value from the paired high/low result registers.

## Dependencies
- Includes <linux/module.h>
- Includes <asm/adc.h>
- Includes <asm/io.h>
- Exports symbols to other SH architecture objects or drivers.

## Integration Points
- Publishes `EXPORT_SYMBOL(adc_single);` to other translation units.

## Risks
This is a polling hardware path with no timeout. If the ADC never sets its done bit, callers spin forever; if the register definitions drift, the function returns garbage samples.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
- Consumers linking against the exported symbol are an additional build-time guardrail.
