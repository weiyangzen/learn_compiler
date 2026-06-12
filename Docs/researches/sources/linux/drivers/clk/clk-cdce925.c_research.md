# Research: sources/linux/drivers/clk/clk-cdce925.c

## Purpose
Implements the TI CDCE913/925/937/949 family as a multi-PLL I2C clock generator. It models PLLs and output dividers so clients can request rates through the common clock framework.

## Important APIs/data structures
- `struct clk_cdce925_chip_info` describes per-chip PLL and output counts.
- `struct clk_cdce925_chip` holds the regmap, I2C client, PLL objects, and output objects.
- `struct clk_cdce925_pll` and `struct clk_cdce925_output` cache programmed `m/n` and `pdiv` values.
- `cdce925_pll_find_rate()`, `cdce925_pll_prepare()`, `cdce925_clk_determine_rate()`, and `cdce925_clk_prepare()` implement the core translation between clock requests and device register fields.

## Control flow
- `cdce925_probe()` enables supplies, initializes a custom regmap bus, reads board configuration, and registers PLL clocks first.
- PLL clocks accept a single input parent, choose bypass or multiplied mode, and defer actual register writes to `prepare()` because I2C operations may sleep.
- Output Y1 is treated specially with its own 10-bit divider ops; Y2+ are connected pairwise to PLL1..PLL4 with `CLK_SET_RATE_PARENT`.
- Optional child DT nodes such as `PLL1` can seed initial PLL frequency and spread-spectrum settings during probe.
- OF clock provider export returns output clocks only.

## Dependencies
- I2C plus custom single-byte transfer formatting for this device family.
- Regulator supplies `"vdd"` and `"vddout"`.
- CCF helpers and DT parent discovery.
- `gcd()` and divider arithmetic for rational reduction.

## Integration points
- Matches both OF compatibles (`ti,cdce913` through `ti,cdce949`) and legacy I2C IDs.
- Board DT can specify `xtal-load-pf`, child PLL clock-frequency, and spread-spectrum properties.
- Downstream consumers request rates on the output clocks and let the framework propagate changes into parent PLLs.

## Risks
- PLL frequency assignment is explicitly first-come-first-serve, so competing consumers of outputs sharing one PLL can interfere.
- Register writes mostly ignore individual return codes in helper-style loops, so transient I2C failures during prepare may be hard to localize.
- The driver assumes fixed wiring of Y1 to input and Y2+/pair-to-PLL routing, which simplifies the model but hides any board-specific remuxing.

## Test/build signals
- No KUnit or self-tests are present.
- Build signals are the family-specific OF/I2C match tables and successful regmap initialization.
- Runtime validation depends on successful regulator enablement, provider registration, and rate propagation through `clk_set_rate()`.
