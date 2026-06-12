# Research: sources/linux/drivers/clk/sprd/composite.c

## Purpose
This file implements the `clk_ops` for Spreadtrum composite clocks that combine a parent mux and a divider inside one register block. It lets SoC descriptions expose a single logical clock whose source select and rate division are both hardware-controlled.

## Important APIs/Data Structures
The implementation operates on `struct sprd_comp`, defined in `composite.h`, which contains `struct sprd_mux_ssel`, `struct sprd_div_internal`, and `struct sprd_clk_common`. The exported API is `sprd_comp_ops`, whose methods delegate to `divider_determine_rate()`, `sprd_div_helper_recalc_rate()`, `sprd_div_helper_set_rate()`, `sprd_mux_helper_get_parent()`, and `sprd_mux_helper_set_parent()`.

## Control Flow
For rate queries, `sprd_comp_recalc_rate()` reads divider state through the shared divider helper. For rate changes, `sprd_comp_set_rate()` writes the divider field only; mux state is handled separately by `.get_parent` and `.set_parent`. `sprd_comp_determine_rate()` asks the generic divider algorithm for a legal division ratio based on the configured width, while parent selection goes through the shared mux helper and its optional translation table.

## Dependencies
This file depends on `composite.h`, which in turn depends on both `mux.h` and `div.h`. Runtime behavior also depends on a valid `regmap` pointer already being installed into `common.regmap` by the shared probe path.

## Integration Points
The SoC description files use `SPRD_COMP_CLK*` macros to instantiate these objects for UART, I2C, GPU, CSSYS, and many other clocks. The actual parent and divider field geometry come entirely from those macro parameters, so this file is the generic execution engine behind a large fraction of SC9860 and SC9863A clock definitions.

## Risks
There is no atomic coordination between parent switch and divider rewrite, so callers that change both may observe transient intermediate rates. The code also assumes the divider field follows the standard Linux divider semantics; unusual hardware encoding would need a different helper rather than this generic implementation.

## Test/Build Signals
Successful linkage of `sprd_comp_ops` into SoC drivers is the build signal. Runtime signals are correct parent reporting, successful `clk_set_parent()` and `clk_set_rate()` operations on composite clocks, and absence of regmap access failures during those operations.
