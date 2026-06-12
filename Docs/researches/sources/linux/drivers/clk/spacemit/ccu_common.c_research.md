# Research: sources/linux/drivers/clk/spacemit/ccu_common.c

## Purpose
This file implements the reusable probe and registration path shared by SpacemiT CCU drivers. It converts a matched `spacemit_ccu_data` description into registered `clk_hw` providers and, when requested, a sibling auxiliary reset controller.

## Important APIs/Data Structures
`spacemit_ccu_probe()` is the exported entry point used by K1 and K3 platform drivers. Internally, `spacemit_ccu_register()` allocates `struct clk_hw_onecell_data`, populates each `struct ccu_common` with `regmap` pointers, and calls `devm_clk_hw_register()`, while `spacemit_ccu_reset_register()` builds a `struct spacemit_ccu_adev` around an `auxiliary_device`.

## Control Flow
Probe starts by converting the device node into a base regmap and, for PLL blocks, optionally follows the `spacemit,mpmu` phandle to fetch the lock-status regmap. It then reads the matched `spacemit_ccu_data`, registers all clocks in the provided array, installs the OF clock provider, and finally creates the reset auxiliary device when `reset_name` is non-NULL.

## Dependencies
The implementation depends on Linux `regmap`, OF helpers, the auxiliary bus, managed resource allocation, and the `struct ccu_common` layout from `ccu_common.h`. It also depends on `soc/spacemit/ccu.h` for the reset auxiliary wrapper type.

## Integration Points
K1 and K3 call `spacemit_ccu_probe()` from their `probe` callbacks and pass the PLL compatible string so this helper knows when it must fetch a second regmap for lock polling. Reset integration is decoupled from clocks through the auxiliary-device path, so clock nodes and reset nodes remain associated with the same DT node and parent device.

## Risks
This layer assumes every `clk_hw` in a `spacemit_ccu_data` array is backed by a `struct ccu_common`; using it with a foreign clock type would corrupt setup. Reset registration allocates IDs from a global `IDA`, so lifetime bugs or partial failures would show up as leaked auxiliary IDs or duplicated reset device names.

## Test/Build Signals
The file exports `spacemit_ccu_probe` in the `CLK_SPACEMIT` namespace. Good runtime signals are successful `devm_of_clk_add_hw_provider()` installation and clean reset auxiliary registration; error logs such as `Cannot register clock`, `failed to add clock hardware provider`, or `failed to register resets` are the main negative signals.
