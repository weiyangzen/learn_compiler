# Research: sources/linux/drivers/clk/spacemit/ccu_mix.c

## Purpose
This file implements the reusable gate, factor, divider, mux, and mixed mux/divider/gate clock operations used across SpacemiT CCU topologies. It is the generic execution layer behind the macro-heavy declarations in SoC-specific files.

## Important APIs/Data Structures
The major outputs are the exported ops tables: `spacemit_ccu_gate_ops`, `spacemit_ccu_factor_ops`, `spacemit_ccu_mux_ops`, `spacemit_ccu_div_ops`, and the mixed gate variants. Runtime state lives in `struct ccu_mix`, especially its `gate`, `div`, `mux`, and `common.mask_fc` members.

## Control Flow
Gate operations map directly to bit updates in the control register, with optional inversion handling. Divider and mux rate changes go through `ccu_mix_calc_best_rate()` to scan parents and divider values, then write the selected value and optionally trigger an FC bit through `ccu_mix_trigger_fc()`, which polls until hardware clears the bit.

## Dependencies
The file depends on `ccu_mix.h`, `ccu_common.h`, Linux clock-provider helpers such as `divider_recalc_rate()`, and regmap polling support through `regmap_read_poll_timeout_atomic()`.

## Integration Points
Almost every non-PLL SpacemiT clock in `ccu-k1.c` and `ccu-k3.c` is backed by one of these ops tables. The FC-trigger support is especially important for CPU, interconnect, display, and other clocks whose hardware requires an explicit frequency-change handshake after writing mux or divider fields.

## Risks
The rate search is brute-force over every parent and every divider value, which is simple but assumes small divider fields and monotonic enough inputs to be practical. The FC path depends on correctly declared `reg_fc` and `mask_fc`; if a SoC file points those at the wrong register or bit, rate changes may appear to hang or complete too early.

## Test/Build Signals
This file exports multiple ops tables in the `CLK_SPACEMIT` namespace. Good signals are successful registration of macro-generated clocks and successful runtime parent changes or divider changes without poll timeouts from `ccu_mix_trigger_fc()`.
