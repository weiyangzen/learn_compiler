# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_dpi_regs.h

## Purpose

This header defines the register offsets and bit fields for MediaTek DPI and DPINTF hardware. It is consumed by `mtk_dpi.c` to program enable/reset, timing generation, output format, color conversion, DDR/dual-edge behavior, limits, embedded sync, matrix selection, status, checksum, and test-pattern registers.

## Important APIs/Data Structures

- The file has no functions or structs; it exposes macros for register offsets and bit masks.
- Core register groups include `DPI_EN`, `DPI_RET`, interrupt enable/status, `DPI_CON`, output setting, size, DDR setting, horizontal and vertical timing, background, FIFO, status, checksum, YUV and embedded sync, matrix selection, and pattern generator.
- Separate DPI and DPINTF fields are represented for input 2P, YUV422 enable, CSC enable, channel swap, and timing/size masks.
- Constants map hardware values for output bit depth, channel order swaps, YC mapping, matrix selection, and pattern selection.

## Control Flow

- There is no control flow in this header.
- `mtk_dpi.c` uses these macros in masked MMIO writes while enabling/disabling the block, resetting it, configuring sync timing, programming color format, selecting dual-edge behavior, and exposing debug test patterns.

## Dependencies

- The macros use Linux `BIT()` and `GENMASK()` supplied by the including compilation unit.
- The names are tied to the register layout expected by the MediaTek DPI and DPINTF hardware variants represented in `struct mtk_dpi_conf`.

## Integration Points

- `mtk_dpi.c` selects DPI versus DPINTF masks and bits through SoC configuration data, but both sets of values come from this header.
- Bridge bus-format negotiation maps media-bus formats to `OUT_BIT_*`, `SWAP_*`, `YC_MAP_*`, `YUV422_EN`/`DPINTF_YUV422_EN`, and CSC fields.
- Debugfs test-pattern support writes `DPI_PATTERN0` using `DPI_PAT_EN` and `DPI_PAT_SEL`.

## Risks

- Register masks such as dimension and size fields differ between DPI and DPINTF; using the wrong mask truncates mode timings.
- Several field names encode hardware spelling, including `Y_LIMINT_*`; renaming without updating consumers would break builds.
- The header relies on include order for `BIT`/`GENMASK`, so it is not fully standalone.
- Changes to shared constants like `CH_SWAP_MASK` or `OUT_BIT_MASK` affect every SoC configuration using `mtk_dpi.c`.

## Test/Build Signals

- Compilation of `mtk_dpi.c` is the basic signal that all macros remain available.
- Register-write tracing should validate timing, polarity, color format, dual-edge, input 2P, and test-pattern writes across DPI and DPINTF compatible devices.
- Mode tests near 12-bit versus 16-bit output and DPINTF 16-bit timing masks are useful for catching field-width errors.
