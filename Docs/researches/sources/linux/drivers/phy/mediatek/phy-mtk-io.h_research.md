# Research: sources/linux/drivers/phy/mediatek/phy-mtk-io.h

## Purpose
- Provides small read-modify-write helpers for MediaTek PHY MMIO registers.
- Standardizes clear, set, masked update, and constant bitfield update operations across MediaTek PHY drivers.

## Important APIs/Data Structures
- `mtk_phy_clear_bits()` clears selected bits in a 32-bit MMIO register.
- `mtk_phy_set_bits()` sets selected bits.
- `mtk_phy_update_bits()` updates a masked set of bits from a prepared value.
- `mtk_phy_update_field()` combines `FIELD_PREP()` with a compile-time constant mask check.

## Control Flow
- Each inline helper reads the register, modifies the local value, and writes it back.
- `mtk_phy_update_field()` uses `BUILD_BUG_ON_MSG()` to reject non-constant masks at build time.

## Dependencies
- Depends on `linux/bitfield.h` for `FIELD_PREP()` and `linux/io.h` for `readl()`/`writel()`.

## Integration Points
- Used by HDMI, MIPI CSI, MIPI DSI, and PCIe MediaTek PHY sources in this work item.
- Encourages consistent field access instead of open-coded register manipulation.

## Risks
- Helpers are not locked; callers must handle concurrent register access when hardware blocks are shared.
- `mtk_phy_update_field()` only supports masks that are constant and continuous enough for `FIELD_PREP()`.

## Test/Build Signals
- Build-time failure is expected if a caller passes a non-constant mask to `mtk_phy_update_field()`.
- Runtime validation is visible through correct register programming in consuming drivers.
