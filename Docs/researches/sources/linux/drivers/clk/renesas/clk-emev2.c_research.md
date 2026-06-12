# Research: sources/linux/drivers/clk/renesas/clk-emev2.c

## Purpose
This file provides early clock support for the EMMA Mobile EV2 SMU block. It initializes a shared SMU register mapping, deasserts selected peripheral resets, and registers simple divider and gate clocks described by DT.

## Important APIs/Data Structures
- Global `smu_base` caches the mapped SMU register window.
- `emev2_smu_init()` locates the `renesas,emev2-smu` node, maps it, programs STI clock source, and deasserts UART/IIC resets.
- `emev2_smu_clkdiv_init()` and `emev2_smu_gclk_init()` register divider and gate clocks using DT-provided `reg` tuples.

## Control Flow
The first clock registration lazily calls `emev2_smu_init()` if `smu_base` is unset. `CLK_OF_DECLARE` hooks then create either a divider or a gate clock and publish it through `of_clk_add_provider()`.

## Dependencies
It depends on OF address helpers, common clock framework registration helpers, and the presence of a matching SMU node in the device tree.

## Integration Points
The file handles DT compatibles `renesas,emev2-smu-clkdiv` and `renesas,emev2-smu-gclk`, while internally searching for `renesas,emev2-smu` as the shared register provider.

## Risks
Initialization uses `BUG_ON()` for missing SMU resources, so DT or mapping mistakes are fatal. The global mutable `smu_base` also assumes a single SMU instance and simple early-boot ordering.

## Test/Build Signals
Build signals are straightforward compilation against OF and CCF helpers. Runtime signals are successful early clock-provider registration and the expected reset deassertion for STI, UART, and IIC blocks.
