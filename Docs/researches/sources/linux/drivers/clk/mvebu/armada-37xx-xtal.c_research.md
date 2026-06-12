# Research: sources/linux/drivers/clk/mvebu/armada-37xx-xtal.c

## Purpose
- Registers the Armada 37xx crystal reference clock by reading a syscon latch bit that selects between 25 MHz and 40 MHz modes.

## Important APIs/Data Structures
- The driver reads `NB_GPIO1_LATCH` and checks `XTAL_MODE` to pick the fixed rate.
- Probe registers a single fixed-rate `clk_hw` and publishes it as a simple OF clock provider.

## Control Flow
- Probe gets the parent syscon node, converts it to a regmap, reads the latch register, selects the crystal rate, optionally overrides the output name from DT, registers the fixed-rate clock, and adds the provider.
- Remove only deletes the provider.

## Dependencies
- Uses syscon/regmap plus the common clock framework.

## Integration Points
- Bound to `marvell,armada-3700-xtal-clock`.
- Provides the `xtal` parent used by Armada 37xx peripheral clocks.

## Risks
- The registered fixed-rate `clk_hw` is not explicitly unregistered on remove, so resource lifetime relies on the boot-driver model and limited teardown expectations.
- If the parent syscon node is absent or mismatched, probe cannot recover.

## Test/Build Signals
- Build signal: builtin platform driver.
- Runtime signal: probe emits explicit errors for missing parent, regmap acquisition failure, or register-read failure.
