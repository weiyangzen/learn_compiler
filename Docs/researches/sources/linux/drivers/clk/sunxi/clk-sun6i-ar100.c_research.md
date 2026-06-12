# Research: sources/linux/drivers/clk/sunxi/clk-sun6i-ar100.c

## Purpose
Provides the Allwinner A31 AR100 clock as a factors-based clock with parent muxing and divide-only rate programming. The AR100 is a management core, so this file packages its register encoding into the generic `clk-factors` layer.

## Important APIs/data structures
- `sun6i_get_ar100_factors()`: computes factor fields `m` and `p` for a requested rate.
- `sun6i_ar100_config`: bit layout for `m` and `p`.
- `sun6i_ar100_data`: `factors_data` describing mux position, masks, config table, and factor getter.
- `sunxi_factors_register()`: generic registration backend used in probe.

## Control flow
Probe maps the register block and calls `sunxi_factors_register()` with `sun6i_ar100_data` and a shared spinlock. The factor getter enforces divide-only behavior, picks a shift (`p`) that keeps the post-shift divider within five bits, clamps the divider to 32, then stores the resulting fields back into the request.

## Dependencies
- The shared Sunxi factors framework from `clk-factors.h`.
- Platform device probing and OF matching.
- MMIO access managed through `devm_platform_ioremap_resource()`.

## Integration points
- Compatible string: `allwinner,sun6i-a31-ar100-clk`.
- Integrates with the generic Sunxi factors code rather than implementing `clk_ops` locally.
- Stores the returned clock pointer in platform driver data for potential later use.

## Risks
- The factor algorithm always rounds toward achievable lower rates; latency-sensitive firmware could see larger-than-expected undershoot at low targets.
- Probe treats a `NULL` return from `sunxi_factors_register()` as `-ENOMEM`, which may hide more specific registration failures if that backend changes semantics.
- No local teardown or provider-registration error handling is visible here because it is delegated to the factors helper.

## Test/build signals
- Built as a builtin platform driver with suppressed bind attributes.
- Practical validation is successful clock registration and correct AR100 firmware operation across rate changes.
- No unit tests; behavior is largely exercised through the generic Sunxi factors implementation.
