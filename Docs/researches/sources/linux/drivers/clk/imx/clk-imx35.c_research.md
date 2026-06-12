# Research: sources/linux/drivers/clk/imx/clk-imx35.c

## Purpose
Defines the i.MX35 clock tree, including CPU/ARM/AHB divider relationships, revision-aware clock consumers, many peripheral gates, and setup policy for timers and UART clocks.

## Important APIs/Data Structures
Uses `clk[clk_max]`, `clk_onecell_data`, and local `struct arm_ahb_div` entries in `clk_consumer[]` to bind divider consumers. Main logic lives in `_mx35_clocks_init()` with DT entry through `mx35_clocks_init_dt()`.

## Control Flow
`mx35_clocks_init_dt()` maps CCM and calls `_mx35_clocks_init()`, which constructs the tree, validates clocks, registers consumer aliases from `clk_consumer[]`, enables `spba` and `emi` AHB clocks, adjusts GPT parentage for known timer correctness, registers UART clocks, prints silicon revision, and then publishes the provider.

## Dependencies
Depends on the shared i.MX helper library, delay/MM headers, silicon revision helpers, and DT support.

## Integration Points
Provides the `fsl,imx35-ccm` clock provider and multiple `clkdev` consumer mappings for ARM/AHB divider users. The init-time GPT parent adjustments integrate clock policy with platform timer expectations.

## Risks
This file mixes clock-tree construction with board/platform policy, so changes can affect both structure and boot behavior. As in the other legacy i.MX files, there is little unwind logic, and correctness relies on the long sequence of manual registrations staying aligned with the enum ordering.

## Test/Build Signals
Runtime signals are working system timers, UART clock availability, proper enabled SPBA/EMI buses, and the expected silicon revision banner. Broken divider-consumer aliases would show up in CPU/bus-related consumers rather than clock registration itself.
