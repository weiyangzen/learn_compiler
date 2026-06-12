# Research: sources/linux/drivers/clk/sunxi/clk-sun8i-apb0.c

## Purpose
Implements the A23 APB0 clock as a simple two-bit divider, with support for both early OF clock setup and later platform-device probing. This dual path accommodates direct DT clock nodes and MFD-instantiated nodes.

## Important APIs/data structures
- `sun8i_a23_apb0_register()`: common helper that registers the divider clock and OF provider.
- `sun8i_a23_apb0_setup()`: `CLK_OF_DECLARE_DRIVER` init path.
- `sun8i_a23_apb0_clk_probe()`: platform-driver probe path.
- `clk_register_divider()`: actual CCF clock constructor.

## Control flow
Both init paths converge on `sun8i_a23_apb0_register()`. That helper resolves the single parent, reads an optional `clock-output-names` override, registers a standard 2-bit divider clock, and publishes it through `of_clk_add_provider()`. The OF-setup path manually maps and later unmaps/releases resources on failure; the platform-driver path uses managed mapping and just returns `PTR_ERR_OR_ZERO(clk)`.

## Dependencies
- OF early-init registration macros and builtin platform driver support.
- CCF divider helpers.
- OF address/resource mapping helpers.

## Integration points
- Compatible string: `allwinner,sun8i-a23-apb0-clk`.
- Explicitly handles MFD-created nodes by suppressing the `-EINVAL` log from `of_io_request_and_map()`.
- Exports a single clock provider used by later APB0-gate consumers.

## Risks
- Two registration paths increase the chance of double-registration or lifecycle drift if board integration changes.
- The early-init path has manual cleanup and is more error-prone than the managed probe path.
- Parent and name resolution failures are fatal and have no fallback beyond node defaults.

## Test/build signals
- Built both as an OF early-init clock and as a builtin platform driver.
- A successful build should allow either DT-only or MFD-backed instantiation.
- Runtime validation is a correctly visible APB0 clock and healthy downstream APB0 peripherals.
