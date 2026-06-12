# Research: sources/linux/drivers/gpu/drm/sun4i/sun6i_drc.c

## Purpose
This file implements a minimal component driver for the Allwinner Dynamic Range Control block. It currently powers and clocks the hardware but does not expose image-processing controls.

## Important APIs/Data Structures
- `struct sun6i_drc` stores bus clock, module clock, and reset control.
- `sun6i_drc_bind()` deasserts reset, enables the bus clock, sets the module clock to 300 MHz exclusively, and enables it.
- `sun6i_drc_unbind()` releases the exclusive rate, disables clocks, and asserts reset.

## Control Flow
Probe registers a component. Bind allocates driver state, obtains reset and clocks, deasserts reset, enables `ahb`, locks `mod` to 300 MHz, and enables `mod`. Error paths unwind clock and reset state. Unbind reverses the bring-up.

## Dependencies
The file depends on Linux component, clk, reset, platform device, module, and device-tree matching APIs.

## Integration Points
It participates in the sun4i DRM component graph for SoCs with DRC nodes and matches `sun6i-a31`, `sun6i-a31s`, `sun8i-a23`, `sun8i-a33`, and `sun9i-a80` DRC compatibles.

## Risks
The component has no register programming or DRM property surface, so it may only satisfy pipeline clock/reset requirements. Exclusive clock-rate failure prevents bind, and there is no runtime PM.

## Test/Build Signals
Build signal is successful module registration. Runtime signals are component bind success, a 300 MHz module clock where supported, reset deassertion while active, and clean unbind releasing the exclusive rate.
