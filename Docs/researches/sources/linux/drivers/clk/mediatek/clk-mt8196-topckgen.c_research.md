# Research: sources/linux/drivers/clk/mediatek/clk-mt8196-topckgen.c

## Purpose
Defines the primary MT8196 top clock generator tree: fixed-factor derivatives, parent muxes, and audio composite dividers/gates.

## Important APIs/Data Structures
- The file declares 47 fixed-clock or fixed-factor roots that become parent candidates for later muxes and gates.
- Mux/composite tables contribute 47 mux-style selectors that encode parent arrays and register bitfields for top-level clock source selection.
- Divider/composite divider entries contribute 2 programmable divider outputs, primarily for audio or top-clock fanout paths.
- Clock publication is grouped through descriptor objects `topck_desc` that are passed to the common MediaTek probe helpers or selected through OF match data.

## Control Flow
- The file is declarative: static tables are built at compile time and the runtime path is mostly delegated to `mtk_clk_simple_probe`, which consumes `OF match data` and publishes the descriptor without custom per-clock logic.
- Remove handling is paired with `mtk_clk_simple_remove`; either the helper tears down the published descriptor, or the custom remove path explicitly drops the OF provider, unregisters clocks, and frees `clk_data`.

## Dependencies
- Clock IDs come from `dt-bindings/clock/mediatek,mt8196-clock.h`, so the source and its corresponding DT bindings must stay synchronized.
- The implementation depends on the MediaTek clock helper layer provided by `clk-mux.h`, `clk-mtk.h`.

## Integration Points
- Device-tree integration is via compatibles: `mediatek,mt8196-topckgen`.
- Once probing succeeds, the driver becomes a Common Clock Framework provider for downstream subsystem drivers and DT consumers.

## Risks
- The main risk is metadata drift between this table-driven driver, the DT bindings, and the actual hardware register layout, because the code contains very little runtime validation.

## Test/Build Signals
- The source exports device-table metadata, which is a compile-time signal that the driver is meant to bind through either OF matching or platform IDs in normal kernel builds.
- Module metadata is present, so this file is prepared for modular builds unless the driver registration macro forces built-in behavior.
- There are no file-local tests; the main build signal is successful compilation against the MediaTek clock framework and successful probe-time registration through the shared helper path.
