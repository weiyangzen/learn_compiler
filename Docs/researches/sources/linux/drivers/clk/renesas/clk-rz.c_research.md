# Research: sources/linux/drivers/clk/renesas/clk-rz.c

## Purpose
This file implements the RZ/A1 standalone CPG clock provider. It creates the PLL clock from mode-pin input selection and approximates the variable `i` and `g` clocks as fixed-factor outputs based on current hardware register state.

## Important APIs/Data Structures
- `rz_cpg_read_mode_pins()` reads board mode pins through fixed physical addresses.
- `rz_cpg_register_clock()` handles `pll`, `i`, and `g`.
- `frqcr_tab[]` translates FRQCR bitfields into fixed-factor multipliers used for the simplified `i` and `g` outputs.

## Control Flow
`rz_cpg_clocks_init()` counts `clock-output-names`, allocates onecell storage, maps the CPG registers, registers each supported clock name, publishes the provider, and calls `cpg_mstp_add_clk_domain()` for downstream MSTP-managed devices.

## Dependencies
It depends on low-level MMIO access, OF helpers, fixed-factor clock registration, and the generic Renesas MSTP helper.

## Integration Points
The DT compatible is `renesas,rz-cpg-clocks`. Consumers use the exported clocks by name, and MSTP devices rely on the attached PM domain path.

## Risks
The file explicitly documents that `i` and `g` are not modeled fully and are registered at their current speed only. That simplification is acceptable for bring-up but risky if later code expects full dynamic clock control.

## Test/Build Signals
Build signals are successful compile/link with OF and MMIO helpers. Runtime signals are correct PLL parent selection from mode pins and usable `i`/`g` clocks for basic system bring-up.
