# Research: sources/linux/drivers/net/wireless/mediatek/mt76/Kconfig

## Purpose

This file defines common mt76 driver-family Kconfig symbols and includes chip-specific mt76 Kconfig files. It separates core, USB, SDIO, shared library, LED, Connac, MT792x, and optional NPU support from individual device selections.

## Important APIs and Data Structures

- `MT76_CORE` is a tristate core symbol that selects `PAGE_POOL`.
- `MT76_LEDS` is a boolean LED helper option gated by `MT76_CORE` and `LEDS_CLASS`.
- `MT76_USB` and `MT76_SDIO` are transport-layer tristates that depend on `MT76_CORE`.
- `MT76x02_LIB`, `MT76x02_USB`, `MT76_CONNAC_LIB`, `MT792x_LIB`, and `MT792x_USB` define shared library components.
- `MT76_NPU` enables optional NPU integration when the mt76 core is present.
- `source` lines include Kconfig for mt76x0, mt76x2, mt7603, mt7615, mt7915, mt7921, mt7996, and mt7925.

## Control Flow

Kconfig resolves dependencies and selects for shared mt76 components first, then exposes chip-family submenus through sourced files. Chip-specific options can select common symbols to pull in shared code.

## Dependencies

The file depends on Kconfig, `PAGE_POOL`, `LEDS_CLASS`, and child Kconfig files. Transport and library symbols depend on `MT76_CORE` either directly or through `select`.

## Integration Points

The symbols declared here are consumed by `mt76/Makefile` to decide which object aggregates and chip directories to compile. `MT76_NPU` also changes DMA register access paths in `dma.h` and adds `npu.o` in the Makefile.

## Risks

- `select` can enable common code without exposing all lower-level dependencies in this file, so child Kconfig constraints must remain correct.
- `MT76_LEDS` has a mixed built-in/module dependency expression that must stay aligned with LED class linkage rules.
- Adding chip families requires updating both this Kconfig and the mt76 Makefile.

## Test/Build Signals

Configuration tests should confirm that chip options pull in `MT76_CORE` and transport/library symbols as expected. Build matrix coverage should include PCI, USB, SDIO, Connac, MT792x, NPU, and LED combinations.
