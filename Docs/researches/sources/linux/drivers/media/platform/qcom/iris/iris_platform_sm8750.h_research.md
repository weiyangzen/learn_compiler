# Research: sources/linux/drivers/media/platform/qcom/iris/iris_platform_sm8750.h

## Purpose
This header supplies SM8750-specific clock and reset fragments for the Gen2 platform data.

## Important APIs/data structures
It defines `sm8750_clk_reset_table` with `bus`, and `sm8750_clk_table` mapping Iris clock roles to names including AXI, controller, AHB, hardware freerun, BSE, VPP0, VPP1, and APV hardware clocks.

## Control flow
There is no executable control flow. `sm8750_data` uses the arrays directly.

## Dependencies
The `platform_clk_data` type and clock-role enum are provided by `iris_platform_common.h` through `iris_platform_gen2.c`.

## Integration points
`iris_resources.c` resolves these logical clock types to clock handles. `iris_vpu3x.c` and `iris_vpu4x.c` power paths enable and disable SM8750 hardware clocks through those logical roles.

## Risks
The broader clock table reflects VPU35/VPU4x-style hardware. Missing any clock name in device tree or assigning a wrong role can break partial power-up, APV/VPP operation, or power-off cleanup.

## Test/build signals
Runtime signals are successful SM8750 probe, VPU35 power-on/off, encode/decode stream-on, APV/VPP clock toggling, and suspend/resume under load.
