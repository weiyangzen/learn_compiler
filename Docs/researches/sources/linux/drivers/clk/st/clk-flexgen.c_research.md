# Research: sources/linux/drivers/clk/st/clk-flexgen.c

## Purpose
This file implements the ST FlexGen clock block: a composite output clock with parent muxing, two divider stages, gate control, and an optional asynchronous mode bit. It also contains the DT setup code that instantiates one FlexGen output per declared channel.

## Important APIs/Data Structures
`struct flexgen` embeds `clk_mux`, `clk_gate`, and `clk_divider` members behind one `clk_hw`. `struct clkgen_data` and `struct clkgen_clk_out` describe compatible-specific output naming and flags. `clk_register_flexgen()` is the local constructor, and `flexgen_of_match[]` maps compatibles to policy data.

## Control Flow
Runtime ops delegate to generic mux/gate/divider helpers after rebinding child `clk_hw` objects with `__clk_hw_set_clk()`. `flexgen_set_rate()` chooses whether to use the pre-divider or final divider first based on the requested divisor. DT setup in `st_of_flexgen_setup()` maps the parent register block, resolves parents, picks compatible-specific output metadata, registers each clock, and publishes a onecell provider.

## Dependencies
It depends on generic Linux clock-provider operations, OF helpers, MMIO accessors, and compatible-specific metadata defined in the same file.

## Integration Points
The file integrates through `CLK_OF_DECLARE(flexgen, "st,flexgen", ...)` and related compatible strings such as `st,flexgen-audio` and `st,flexgen-stih418-c0`. Downstream consumers receive clocks by output index or `clock-output-names`.

## Risks
The output constructor assumes fixed register layouts derived from `idx`. A bad index-to-register mapping or wrong compatible output table can silently wire the wrong clock. The control-mode bit handling in `flexgen_set_rate()` also means asynchronous/synchronous behavior depends on correct compatible selection.

## Test/Build Signals
Build success requires the file to link with OF and clock-provider support. Runtime signals are successful early `CLK_OF_DECLARE()` setup, correct output count registration, sane parent reporting in debug logs, and rate changes that preserve bus-critical clocks listed in the compatible tables.
