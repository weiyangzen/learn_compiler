# Research: sources/linux/drivers/clk/sifive/Kconfig

## Purpose
This Kconfig file defines build-time enablement for SiFive clock drivers, specifically the PRCI driver used on Linux-capable SiFive SoCs.

## Important APIs/Data Structures
- `menuconfig CLK_SIFIVE` groups SiFive SoC clock support under a common switch.
- `config CLK_SIFIVE_PRCI` enables the PRCI driver and selects `RESET_CONTROLLER`, `RESET_SIMPLE`, and `CLK_ANALOGBITS_WRPLL_CLN28HPC`, which are functional dependencies of the implementation.

## Control Flow
There is no runtime control flow. The file controls whether `sifive-prci.o` is compiled and which supporting subsystems are automatically selected when the PRCI driver is enabled.

## Dependencies
- Tied to architecture selection via `ARCH_SIFIVE` or `COMPILE_TEST`.
- Pulls in reset-controller support and the Analog Bits WRPLL helper library through `select`.

## Integration Points
- Directly drives the Makefile target in the same directory.
- Encodes the fact that the PRCI driver is both a clock provider and a reset controller.

## Risks
- `select` forces several dependencies on, so incorrect broad enablement can increase kernel footprint even in compile-test builds.
- The help text only names FU540/FU740; extending the driver to new SoCs requires keeping this menu entry aligned with the code.

## Test/Build Signals
- Build signal is whether `CONFIG_CLK_SIFIVE_PRCI` produces the PRCI object and linked dependencies.
- `COMPILE_TEST` coverage allows non-SiFive build bots to catch interface regressions.
