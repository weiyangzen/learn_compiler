# Research: sources/linux/drivers/clk/at91/sama5d4.c

## Purpose
This file initializes the SAMA5D4 PMC clock tree during early boot. It extends the earlier AT91 PMC pattern with SAMA5D4-specific PLL limits, an `h32mxck` bus clock, and split peripheral populations that hang either from the main master clock or the 32-bit matrix clock.

## Important APIs/data structures
- `mck_characteristics` and `plla_characteristics`: encode SAMA5D4-specific master and PLLA rate limits.
- `sama5d4_pcr_layout`: describes the peripheral control register format.
- `sama5d4_systemck[]`: system clocks exported from the PMC, including critical DDR-related outputs.
- `sama5d4_periph32ck[]` and `sama5d4_periphck[]`: two peripheral descriptor tables, split by whether the peripheral is parented by `h32mxck` or `masterck_div`.
- `sama5d4_pmc_setup()`: the early registration routine bound through `CLK_OF_DECLARE()`.

## Control flow
The setup routine first resolves slow-clock and crystal parents from DT, maps the PMC registers, and allocates `pmc_data`. It registers the main RC oscillator, external oscillator, `mainck`, PLLA, the PLL divider, UTMI, master prescaler/divider, and then the extra `h32mxck` branch. After USB and SMD clock registration, it creates three programmable clocks, all declared system clocks, the `masterck_div`-based peripherals, and finally the `h32mxck`-based peripherals. It publishes the finished tree through `of_clk_add_hw_provider()`.

## Dependencies
- Shared AT91 clock helper functions and layouts from `pmc.h`.
- The common clock framework and syscon/regmap support.
- DT binding IDs from `dt-bindings/clock/at91.h`.
- Parent clocks supplied by the SCKC and board crystal description.

## Integration points
- Serves the `atmel,sama5d4-pmc` compatible via `CLK_OF_DECLARE()` rather than a platform driver, so it is available before late driver probing.
- Exports `h32mxck` as `PMC_MCK2`, letting some peripherals use a different bus domain than the main master clock.
- Keeps DDR-facing clocks marked critical so generic clock-disable logic cannot break a booted system.

## Risks
- The split between `periph32ck` and `periphck` is easy to misconfigure and would attach devices to the wrong bus domain.
- The code uses a single failure path that only frees `pmc_data`; leaked helper registrations would have to be handled by boot-time lifetime assumptions.
- The external crystal path depends on DT naming and optional oscillator bypass behavior being correct.

## Test/build signals
- Build signal: compilation proves the SAMA5D4-specific descriptor tables remain consistent with shared PMC helper APIs.
- Boot signal: consumers should be able to resolve `h32mxck`, `masterck_div`, and the DT-exported peripheral IDs from the PMC provider.
- Runtime signal: rate-sensitive peripherals like SPI, USART, and USB should inherit valid parent ranges from the registered clocks.
