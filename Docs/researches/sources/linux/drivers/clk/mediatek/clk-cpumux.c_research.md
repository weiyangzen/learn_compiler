# Research: sources/linux/drivers/clk/mediatek/clk-cpumux.c

## Purpose
This file implements shared CPU clock mux registration for MediaTek platforms. It adapts `struct mtk_composite` mux descriptions into simple parent-selectable `clk_hw` objects backed by a syscon `regmap`.

## Important APIs/Data Structures
The central structure is `struct mtk_clk_cpumux`, which stores the `clk_hw`, backing `regmap`, register offset, mask, and shift. Public entry points are `mtk_clk_register_cpumuxes()` and `mtk_clk_unregister_cpumuxes()`, and the per-clock runtime behavior is defined by `clk_cpumux_ops`.

## Control Flow
`mtk_clk_register_cpumuxes()` first resolves the provider node into a `regmap` with `device_node_to_regmap()`, then iterates through the supplied `mtk_composite` array. Each mux is allocated and registered by `mtk_clk_register_cpumux()`, which wires `get_parent` and `set_parent` to bitfield reads and `regmap_update_bits()` writes; failures trigger rollback of already-registered clocks.

## Dependencies
The file depends on the CCF core, syscon/regmap infrastructure, `clk-mtk.h` composite descriptions, and kernel allocation/error helpers. It also relies on the caller-supplied onecell array being sized for each mux ID.

## Integration Points
MT2701 uses this helper for early CPU source selection inside `infracfg`, and other MediaTek drivers can reuse it whenever CPU clock routing lives in a syscon block rather than a bespoke register layer. The exported API aligns with the rest of the MediaTek clock registration helpers.

## Risks
Incorrect `mux_width`, `mux_shift`, or ID metadata in the upstream `mtk_composite` table will cause wrong parent decoding or wrong bit writes without local validation. Duplicate IDs are only warned about, so table mistakes can leave partially populated providers that are easy to miss.

## Test/Build Signals
Healthy build signals are successful linking against regmap/syscon and the MediaTek helper layer. Runtime signals include successful provider registration, stable parent reads, correct reparent writes, and clean rollback when one mux registration fails.
