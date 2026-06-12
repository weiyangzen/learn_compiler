# Research: sources/linux/drivers/clk/berlin/berlin2-div.h

## Purpose
Defines the metadata structures and helper macros used to describe Berlin2 divider cells.

## Important APIs/Data Structures
- Flags: `BERLIN2_DIV_HAS_GATE` and `BERLIN2_DIV_HAS_MUX`.
- Mapping macros such as `BERLIN2_PLL_SELECT`, `BERLIN2_DIV_SWITCH`, `BERLIN2_DIV_GATE`, and `BERLIN2_SINGLE_DIV`.
- `struct berlin2_div_map`: register offsets and shifts for one divider cell.
- `struct berlin2_div_data`: high-level SoC description with parents, flags, and map.
- Factory prototype `berlin2_div_register()`.

## Control Flow
No runtime logic lives here. SoC setup files assemble `berlin2_div_data` arrays using the macros, then pass the embedded `map` to `berlin2_div_register()`.

## Dependencies
- Forward-declares `struct clk_hw`.
- Used by both the helper implementation and SoC-specific Berlin registration files.

## Integration Points
- Provides the compact domain-specific language that `bg2.c` and `bg2q.c` use to enumerate divider blocks.
- `BERLIN2_SINGLE_DIV` captures a recurring single-register layout and reduces repeated mapping boilerplate.

## Risks
- The macros make it easy to create internally consistent but hardware-wrong maps because all fields are simple integers.
- Parent ID arrays are external to the map, so the header cannot enforce that mux width and parent count match.

## Test/Build Signals
- Build signal is straightforward: helper and SoC files must agree on these definitions.
- No tests or runtime diagnostics are defined here.
