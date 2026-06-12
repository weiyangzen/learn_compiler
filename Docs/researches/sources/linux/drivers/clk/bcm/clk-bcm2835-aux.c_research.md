# Research: sources/linux/drivers/clk/bcm/clk-bcm2835-aux.c

## Purpose
This driver exposes the BCM2835 auxiliary peripheral gate clocks. It is a small companion to the main CPRMAN driver, covering the auxiliary UART and SPI blocks controlled by the AUX enable register.

## Important APIs/data structures
- `bcm2835_aux_clk_probe()`: the only setup function.
- `struct clk_hw_onecell_data`: onecell container holding the three exported gate clocks.
- Gate-clock registrations for `aux_uart`, `aux_spi1`, and `aux_spi2`.
- Register definitions `BCM2835_AUXIRQ` and `BCM2835_AUXENB`.

## Control flow
Probe retrieves the single parent clock, maps the AUX register block, allocates a onecell clock container, and registers three gate clocks at bits 0, 1, and 2 of `BCM2835_AUXENB`. It then publishes those clocks through `of_clk_add_hw_provider()`. Because the driver is built in through `builtin_platform_driver()`, there is no explicit remove path.

## Dependencies
- Common clock framework gate helpers.
- Platform-driver resource mapping.
- BCM2835 AUX clock binding indices from `dt-bindings/clock/bcm2835-aux.h`.
- A parent clock supplied by DT.

## Integration points
- Complements the main BCM2835 CPRMAN provider by handling a separate register block for auxiliary peripherals.
- Exports a simple onecell provider for consumers that need the auxiliary UART or SPI gates.
- Uses the resolved parent clock name directly, so parent-provider correctness is part of the integration contract.

## Risks
- The code performs minimal per-clock error handling after registration, relying on probe lifetime assumptions and the built-in driver model.
- A wrong parent clock will affect all three gates equally because they all reuse the same parent.
- There is no explicit runtime teardown, so the implementation assumes the AUX clock controller is effectively permanent once probed.

## Test/build signals
- Build signal: the file should be built alongside the main BCM2835 clock driver when `CONFIG_CLK_BCM2835` is enabled.
- Probe signal: the provider should export exactly three clocks for the matching node.
- Functional signal: enabling the auxiliary UART or SPI peripherals should correspond to toggling the relevant AUX enable bits.
