# Research: sources/linux/drivers/clk/meson/clk-regmap.h

## Purpose
Defines the core regmap-backed clock wrapper and the small data structures that parameterize generic gate, divider, and mux behavior for Meson clocks. This header is the common substrate under most Meson clock descriptions.

## Important APIs/Data Structures
- `struct clk_regmap`
  - `hw`: embedded CCF hardware handle.
  - `map`: resolved backing regmap.
  - `data`: pointer to type-specific metadata.
- `to_clk_regmap()`: casts `clk_hw` back to `clk_regmap`.
- `clk_regmap_init()`: public init helper implemented in `clk-regmap.c`.
- `struct clk_regmap_gate_data`: register offset, bit index, and flags for a gate.
- `struct clk_regmap_div_data`: divider register offset, field shape, flags, and optional divider table.
- `struct clk_regmap_mux_data`: mux register offset, value table, mask, shift, and flags.
- Accessors `clk_get_regmap_gate_data`, `clk_get_regmap_div_data`, `clk_get_regmap_mux_data`.
- Exported ops declarations for gate, divider, and mux read-write/read-only variants.

## Control Flow
The header is declarative, but it defines the way most Meson clocks execute:
1. A SoC file instantiates `clk_regmap` with one of the metadata structs in `data`.
2. The clock's `clk_init_data` points at one of the exported ops declared here.
3. Runtime helper code in `clk-regmap.c` casts through `to_clk_regmap()`, reads `data`, and programs the correct register bits.

## Dependencies
- `<linux/device.h>`, `<linux/clk-provider.h>`, and `<linux/regmap.h>` for the underlying kernel types.
- Runtime implementation in `clk-regmap.c`.

## Integration Points
- Included by nearly every Meson clock helper and SoC topology file.
- Forms the interface boundary between declarative SoC tables and reusable regmap-backed clock behavior.
- Specialized helpers such as PLL, MPLL, phase, and CPU dynamic divider types all embed `struct clk_regmap` and reuse `clk_regmap_init`.

## Risks
- `data` is an untyped `void *`, which keeps the wrapper flexible but shifts type safety to the calling code.
- The flag comments note that some generic CCF flags are ignored, so consumers must understand the limits of the regmap-backed implementation.
- Because this header underpins most Meson clock definitions, structural changes here have wide compile and runtime blast radius.

## Test/Build Signals
- Build coverage is extensive because many Meson clock files include this header.
- Runtime signals are indirect but pervasive: successful registration, regmap discovery, and correct gate/divider/mux operation all depend on this contract.
