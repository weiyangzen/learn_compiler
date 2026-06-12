# Research: sources/linux/drivers/dpll/zl3073x/synth.c

## Purpose
This file fetches and caches synthesizer configuration for the ZL3073x driver.

## Important APIs/Data Structures
It exports `zl3073x_synth_state_fetch()` and `zl3073x_synth_state_get()`. State is stored in `struct zl3073x_synth` from `synth.h`, containing base, multiplier, numerator, denominator, and control byte.

## Control Flow
Fetch reads the direct synth control register, opens the synth mailbox under `multiop_lock`, reads base/multiplier/numerator/denominator registers, validates that the denominator is non-zero, and logs the resulting frequency. There is no setter because synth configuration is treated as invariant in this subset.

## Dependencies
It depends on `core.h` register helpers, `synth.h` inline decoding helpers, and register definitions in `regs.h`.

## Integration Points
`core.c` fetches synth state during startup. `core.h`, `prop.c`, and `dpll.c` use the cached synth data to compute output frequencies, output phase granularity, and channel-to-output ownership.

## Risks
A zero denominator from hardware is treated as invalid and aborts startup. Because synth state is read-only here, any future need to reconfigure synths would require extending this module rather than using current cached invariants.

## Test/Build Signals
Runtime signals include valid synth frequency calculation and successful output-pin registration/behavior downstream. Compile-time coverage is small but direct.
