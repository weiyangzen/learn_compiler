# Research: sources/linux/drivers/clk/axs10x/Makefile

## Purpose
This Makefile unconditionally builds the Synopsys AXS10X clock drivers present in this directory.

## Important APIs/data structures
- `obj-y += i2s_pll_clock.o`
- `obj-y += pll_clock.o`
These are the two kbuild rules that make both clock implementations part of the built-in image whenever the directory is entered.

## Control flow
The file has no conditional logic. Once the parent Makefile descends into `drivers/clk/axs10x/`, both objects are always compiled and linked into the kernel image.

## Dependencies
- Standard kbuild `obj-y` semantics.
- The parent build graph deciding when the `axs10x` subdirectory is included.

## Integration points
- Couples the generic AXS10X PLL driver and the AXS10X I2S PLL driver so they are always available together in configurations that include this directory.
- Implies these clock drivers are expected to be built-in rather than loadable modules from this subtree.

## Risks
- Unconditional inclusion increases the chance of unused code being built for every configuration that reaches this directory.
- Any object rename or split must be mirrored here or the implementation will silently disappear from the image.

## Test/build signals
- Build signal: both `i2s_pll_clock.o` and `pll_clock.o` should appear in the built objects for this directory.
- Link signal: successful linkage confirms their exported init or driver symbols remain compatible with the rest of the clock subsystem.
