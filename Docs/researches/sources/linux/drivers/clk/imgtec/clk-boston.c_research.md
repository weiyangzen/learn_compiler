# Research: sources/linux/drivers/clk/imgtec/clk-boston.c

## Purpose
Registers three fixed-rate clocks for the Imagination Boston platform by decoding a board-provided MMCM divider register.

## Important APIs/Data Structures
Uses `struct clk_hw_onecell_data` to publish `input`, `sys`, and `cpu` clocks. Helper `ext_field()` extracts masked fields from the MMCM register, and `clk_boston_setup()` performs the complete DT-time setup.

## Control Flow
The `CLK_OF_DECLARE` hook runs `clk_boston_setup()` early, obtains a regmap from the parent syscon node, reads `BOSTON_PLAT_MMCMDIV`, derives input/system/CPU frequencies, allocates the onecell container, registers three fixed-rate clocks, and exposes them with `of_clk_add_hw_provider()`. Failure paths unwind previously registered clocks and free the onecell allocation.

## Dependencies
Depends on syscon/regmap, OF early clock-provider registration, and `dt-bindings/clock/boston-clock.h` for index definitions.

## Integration Points
Uses the parent node’s syscon rather than its own MMIO mapping. The early declaration is deliberate so CPU frequency is available before timer/counter setup.

## Risks
Clock rates are derived from a single board register, so any firmware or platform mismatch there corrupts all three published clocks. The driver assumes the register encodes divisors in MHz-scaled fields and does not validate zero divisors.

## Test/Build Signals
Boot-time signal is early availability of CPU and system clocks, especially for timer infrastructure. Error logs around regmap lookup, register read, or provider install are the key negative signals.
