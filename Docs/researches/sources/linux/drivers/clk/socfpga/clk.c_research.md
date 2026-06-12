# Research: sources/linux/drivers/clk/socfpga/clk.c

## Purpose
This file is the legacy SoCFPGA clock-driver registration bridge. It binds DT compatible strings to the early-init PLL, peripheral, and gate constructors for both older and Arria10-class 32-bit clock-manager nodes.

## Important APIs/Data Structures
- Six `CLK_OF_DECLARE()` entries connect DT compatibles to `socfpga_pll_init()`, `socfpga_periph_init()`, `socfpga_gate_init()`, `socfpga_a10_pll_init()`, `socfpga_a10_periph_init()`, and `socfpga_a10_gate_init()`.

## Control Flow
There is no internal branching beyond the static declarations. During early boot, the OF clock framework matches the compatible string of each relevant node and invokes the corresponding init function before normal platform-driver probing.

## Dependencies
- Local `clk.h` for the constructor prototypes.
- Linux OF early clock declaration support.

## Integration Points
- Connects the three legacy implementation files and the three Arria10 implementation files to the DT clock-provider bootstrap path.
- Exists only for the 32-bit legacy driver stack; newer Stratix/Agilex families use platform drivers instead.

## Risks
- Compatible-string drift between DT bindings and these declarations would silently prevent early clock registration.
- Because the file is declaration-only, it can be overlooked when adding new legacy SoCFPGA clock node types.

## Test/Build Signals
- Runtime signal is simple: the declared init function either runs for the DT node or it does not.
- Build coverage is trivial because the file only references known prototypes and macros.
