# Research: sources/linux/drivers/clk/clk-gpio.c

## Purpose
Implements GPIO-controlled clocks in three forms: gate clocks, two-parent mux clocks, and fixed-rate root clocks gated by GPIO plus an optional regulator. The file turns simple GPIO lines into CCF providers.

## Important APIs/data structures
- `struct clk_gpio`: minimal `clk_hw` plus `gpio_desc`.
- `struct clk_gated_fixed`: extends `clk_gpio` with optional regulator and fixed rate.
- `clk_gpio_gate_ops`, `clk_sleeping_gpio_gate_ops`, and `clk_gpio_mux_ops`: operation sets chosen based on whether the GPIO can sleep and whether the node is a mux.
- Platform drivers:
  `gpio_clk_driver` for `gpio-mux-clock` / `gpio-gate-clock`,
  `gated_fixed_clk_driver` for `gated-fixed-clock`.

## Control flow
- Gate operations directly set or clear the GPIO, using sleeping or non-sleeping accessors depending on descriptor capabilities.
- Mux operations map GPIO state `0/1` to parent index and rely on `__clk_mux_determine_rate` for parent-rate negotiation.
- `clk_register_gpio()` builds a generic `clk_gpio` object with parent-data indices and registers it as a device-managed clock.
- `gpio_clk_driver_probe()` selects mux vs gate mode from DT compatibility, validates parent count for muxes, acquires the correct GPIO (`select` or `enable`), registers the clock, and publishes a simple provider.
- Fixed-rate gated clocks add regulator sequencing:
  `clk_gated_fixed_prepare()` enables supply,
  gate operations toggle GPIO,
  sleeping variants collapse both supply and GPIO work into prepare/unprepare.
- `clk_gated_fixed_probe()` reads `clock-frequency`, optional `clock-output-names`, optional `vdd` regulator, and optional `enable` GPIO, then chooses sleeping/non-sleeping ops and registers a root provider.

## Dependencies
- Common clock framework.
- GPIO consumer API.
- Optional regulator consumer API.
- Device tree/platform-driver infrastructure.

## Integration points
- Turns DT nodes into leaf clock providers without SoC-specific code.
- Uses standard CCF rate negotiation for mux clocks and fixed-rate reporting for root gated clocks.
- Optional regulator sequencing lets board descriptions express power-domain coupling in the clock provider itself.

## Risks
- Parent indices for mux clocks are hard-coded as `0/1`; DT parent ordering must match hardware wiring.
- Non-sleeping gate ops assume the GPIO accessor is safe in atomic enable/disable contexts.
- The fixed-rate clock is root-only; there is no parent clock dependency beyond regulator/GPIO sequencing.
- Missing or mis-described `clock-frequency` prevents probe entirely for fixed-rate nodes.

## Test/build signals
- Two built-in platform drivers mean this functionality is expected during normal boot for DT-described boards.
- No dedicated local tests are present; behavior mostly wraps well-established GPIO/regulator/CCF primitives.
