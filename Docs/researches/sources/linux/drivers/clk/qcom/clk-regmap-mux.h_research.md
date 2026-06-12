# Research: sources/linux/drivers/clk/qcom/clk-regmap-mux.h

## Purpose
- Declares the descriptor for simple regmap-backed mux clocks and the shared ops used to drive them.

## Important APIs/Data Structures
- `struct clk_regmap_mux` stores the register offset, shift, bit width, optional `parent_map`, and embedded `clk_regmap`.
- Declares `clk_regmap_mux_closest_ops`.

## Control Flow
- Drivers populate the descriptor, set `clk_regmap_mux_closest_ops` in their init data, and register the embedded regmap clock.

## Dependencies
- Depends on `clk-regmap.h` and `common.h` in addition to Linux clock-provider declarations.

## Integration Points
- Widely useful for QCOM muxes whose hardware encoding differs from logical parent ordering.

## Risks
- The struct is a thin register description; incorrect field geometry will misprogram the mux without compile-time protection.

## Test/Build Signals
- Build success with controller drivers using this struct is the main signal.
- Runtime behavior is validated indirectly through parent switching and rate propagation.
