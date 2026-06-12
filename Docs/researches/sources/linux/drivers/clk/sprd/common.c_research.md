# Research: sources/linux/drivers/clk/sprd/common.c

## Purpose
This file provides the shared runtime glue for Spreadtrum clock controller drivers: regmap acquisition for a clock domain and bulk registration of clock hardware plus DT provider exposure. It is the infrastructure layer that the SC9860 and SC9863A drivers delegate to in their probes.

## Important APIs/Data Structures
`sprdclk_regmap_config` defines the default 32-bit MMIO regmap layout. `sprd_clk_set_regmap()` walks a `struct sprd_clk_desc` and stores the resolved regmap into each `struct sprd_clk_common`. `sprd_clk_regmap_init()` chooses one of three regmap sources: explicit `sprd,syscon` phandle, syscon parent node, or a locally mapped MMIO resource. `sprd_clk_probe()` iterates a `struct clk_hw_onecell_data`, registers each `clk_hw` with `devm_clk_hw_register()`, and then exposes them with `devm_of_clk_add_hw_provider()`.

## Control Flow
In normal use, a SoC driver probe obtains its descriptor from OF match data, calls `sprd_clk_regmap_init()`, then calls `sprd_clk_probe()`. `sprd_clk_regmap_init()` resolves the backing register map and mutates every clock entry in the descriptor so later `clk_ops` can access hardware. `sprd_clk_probe()` then performs the actual clock registration loop and finally attaches the onecell provider callback for device-tree consumers.

## Dependencies
The file depends on syscon, regmap, OF resource helpers, platform devices, and the descriptor types declared in `common.h`. It assumes every descriptor’s `clk_clks` array references objects embedding `struct sprd_clk_common`.

## Integration Points
This code is called directly from `sc9860_clk_probe()` and `sc9863a_clk_probe()`, and any future SPRD SoC driver in this directory is expected to follow the same pattern. The `devm_of_clk_add_hw_provider()` call is the integration point that makes the domain visible to DT clients using clock phandles.

## Risks
A descriptor with a missing or wrong `clk_clks` entry leaves some `regmap` pointers unset and later clock operations will access NULL or wrong registers. The parent-node syscon path is compact but subtle, relying on `of_device_is_compatible(np = of_get_parent(node), "syscon") || (of_node_put(np), 0)` sequencing, which is easy to misread and hard to modify safely. Registration stops on the first failed clock, so one bad `clk_hw` blocks the whole provider.

## Test/Build Signals
Useful signals are successful probe, absence of “failed to get syscon regmap” or “Couldn't register clock” messages, and a live DT provider for the domain. Build-wise, the file exports `sprd_clk_regmap_init` and `sprd_clk_probe`, so link success for SoC drivers is a direct indicator.
