# Research: sources/linux/drivers/clk/versatile/Makefile

## Purpose
This Makefile wires the ARM reference-design clock subsystem to its Kconfig symbols and board support options.

## Important APIs/Data Structures
- `obj-$(CONFIG_CLK_ICST)` links `icst.o`, `clk-icst.o`, and `clk-versatile.o`.
- `obj-$(CONFIG_INTEGRATOR_IMPD1)` links `clk-impd1.o`.
- `obj-$(CONFIG_CLK_SP810)` and `obj-$(CONFIG_CLK_VEXPRESS_OSC)` add their respective drivers.

## Control Flow
- Kbuild conditionally includes each object set based on selected symbols.
- `clk-versatile.o` is built only alongside the generic ICST support because it reuses that machinery.

## Dependencies
- Depends on Kconfig symbols from this directory and `CONFIG_INTEGRATOR_IMPD1` from platform support.

## Integration Points
- Board-specific drivers (`clk-impd1.o`, `clk-versatile.o`) sit on top of shared ICST support (`icst.o`, `clk-icst.o`).

## Risks
- `clk-impd1.o` is controlled by platform config, not `CLK_ICST`, even though it depends on ICST code conceptually; platform Kconfig must ensure consistency.

## Test/Build Signals
- The build matrix is the signal: different configs should include or omit each object as intended.
- No tests are defined here.
