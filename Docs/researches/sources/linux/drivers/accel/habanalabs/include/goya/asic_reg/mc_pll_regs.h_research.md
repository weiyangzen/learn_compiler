# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mc_pll_regs.h

## Purpose
This header provides the register map for the memory-controller PLL (`MC_PLL`). It is structurally identical to `ic_pll_regs.h` but targets the clocking domain associated with memory control rather than interconnect logic.

## Important APIs/data structures
The API is the `mmMC_PLL_*` constant family. It includes core PLL parameter registers (`NR`, `NF`, `OD`, `NB`, `CFG`), lock/loss and bypass controls, data-change and reset sequencing, slip watchdog state, four output divider pipelines with factor/command/select/enable/busy registers, clock gating and relaxation controls, and reference measurement plus stability/frequency-calc registers.

## Control flow
The intended flow is clock-domain programming: write PLL parameters, trigger data-change/reset sequencing, configure and enable output dividers, then observe busy/lock/stability state before assuming the MC clock domain is valid. The layout closely mirrors a hardware state machine that expects ordered driver interaction.

## Dependencies
`goya_blocks.h` defines `mmMC_PLL_BASE`, `MC_PLL_MAX_OFFSET`, and `MC_PLL_SECTION`, while `goya_regs.h` exposes the header to consumers that need broad SoC register visibility.

## Integration points
This block integrates with system initialization and reset flows, especially any code that coordinates multiple PLLs. In this subset it is naturally paired with `ic_pll_regs.h` as part of a family of repeated PLL register maps.

## Risks
The key risks are domain confusion and unsafe reuse: because the header looks almost identical to `ic_pll_regs.h`, it is easy to write code that accidentally targets the wrong PLL base. As with all raw PLL MMIO maps, failing to observe busy or stability indicators can cause timing-sensitive failures well outside the register block itself.

## Test/build signals
Build signals are macro availability and compatibility with the aggregated include tree. Runtime signals are explicit: lock, bypass, busy, watchdog, reference-threshold, and `PLL_NOT_STABLE` registers provide the feedback needed to validate memory-clock bring-up and retuning.
