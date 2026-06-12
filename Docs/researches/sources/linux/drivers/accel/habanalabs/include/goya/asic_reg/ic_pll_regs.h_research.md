# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/ic_pll_regs.h

## Purpose
This header defines the register map for the Goya interconnect PLL (`IC_PLL`). It exposes the programmable controls and observability points for generating and distributing the interconnect clock domain.

## Important APIs/data structures
The file exports `mmIC_PLL_*` offsets. The register families are classic PLL controls: `NR`, `NF`, `OD`, and `NB` divisors/feedback terms; `CFG`; loss/lock and bypass registers; data-change and reset controls; a slip watchdog counter; four divider-factor registers with matching command, select, enable, and busy registers; clock gating and relaxation controls; and reference-counter period, thresholds, not-stable indication, and frequency-calculation enable.

## Control flow
The implied flow is PLL bring-up and retune. Software programs divider values, issues divider-factor commands, selects and enables outputs, toggles data-change and reset sequencing, then observes lock, stability, busy, and reference-threshold state. There is no algorithm here, but the register ordering strongly suggests phased reconfiguration rather than ad hoc writes.

## Dependencies
`goya_blocks.h` maps this block at `mmIC_PLL_BASE` with a `0x444` span, matching the highest `FREQ_CALC_EN` offset. `goya_regs.h` aggregates the header into the full device namespace.

## Integration points
The file integrates with other PLL blocks such as `mc_pll_regs.h` through a shared register pattern. It also connects indirectly to reset and bring-up orchestration through higher-level platform code that uses `goya_regs.h` and likely `goya_masks.h` reset helpers.

## Risks
PLL programming is sequencing-sensitive, and this header offers no field-level masks or safety wrappers. Misordered writes, divider/output mismatches, or failing to observe busy/lock state can destabilize a clock domain. The similarity to other PLL headers also makes copy-paste mistakes plausible.

## Test/build signals
Build-time signals are successful inclusion and consistent macro naming. Runtime signals are explicit in the register set: lock interrupt/bypass state, busy flags, watchdog counters, threshold registers, and `PLL_NOT_STABLE` all serve as health indicators for configuration and clock stability.
