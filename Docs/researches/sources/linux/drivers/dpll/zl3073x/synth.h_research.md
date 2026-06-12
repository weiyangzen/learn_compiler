# Research: sources/linux/drivers/dpll/zl3073x/synth.h

## Purpose
This header defines the cached synthesizer state model and publishes helpers to decode its output DPLL, effective frequency, and enablement.

## Important APIs/Data Structures
`struct zl3073x_synth` stores invariant frequency parameters and control byte. Public APIs are `zl3073x_synth_state_fetch()` and `zl3073x_synth_state_get()`. Inline helpers include `zl3073x_synth_dpll_get()`, `zl3073x_synth_freq_get()`, and `zl3073x_synth_is_enabled()`.

## Control Flow
The header does not execute logic itself, but its helpers are embedded in output-frequency calculations and in output/DPLL ownership mapping.

## Dependencies
It depends on `regs.h`, math helpers, and kernel bitfield support.

## Integration Points
`synth.c` populates the data, while `core.h`, `prop.c`, and `dpll.c` consume it.

## Risks
Frequency calculation depends on the exact interpretation of base, multiplier, numerator, and denominator. Misinterpreting any field would misreport every downstream output frequency.

## Test/Build Signals
Compile-time integration is straightforward. Runtime correctness shows up in output frequency and ownership calculations.
