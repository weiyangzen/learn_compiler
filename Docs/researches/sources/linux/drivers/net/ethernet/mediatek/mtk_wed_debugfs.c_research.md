# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_wed_debugfs.c

## Purpose

`mtk_wed_debugfs.c` provides debugfs diagnostics for MediaTek WED hardware. It dumps grouped WED, WDMA, WPDMA, RRO, route-QM, AMSDU, and ring registers, and exposes a manual indexed register read/write pair for direct inspection.

## Important APIs/Data Structures

- `struct reg_dump` describes one dump item: name, offset, dump type, ring/base selector, and optional mask.
- Dump type enums select between literal strings, WED registers, WDMA registers, WPDMA TX/txfree/RX ring registers, and WED RRO registers.
- Macros such as `DUMP_REG`, `DUMP_RING`, `DUMP_WED_RING`, `DUMP_WPDMA_TX_RING`, and `DUMP_WED_MASK` build static register dump arrays.
- Show handlers include `wed_txinfo_show()`, `wed_rxinfo_show()`, `wed_amsdu_show()`, `wed_rtqm_show()`, and `wed_rro_show()`.
- `mtk_wed_hw_add_debugfs()` creates the per-WED debugfs directory and files.

## Control Flow

Each debugfs read obtains `struct mtk_wed_hw` from `seq_file->private`, checks whether a WED device is attached, and calls `dump_wed_regs()` with one or more static register arrays. `dump_wed_regs()` iterates descriptors, prints section headings, selects the correct read accessor based on type, and prints the raw value. `regidx` stores an arbitrary register offset and `regval` reads or writes that offset through the WED regmap.

Debugfs creation names the directory `wedN`, adds `regidx`, writable `regval`, always adds `txinfo`, and adds `rxinfo` for non-v1 hardware. v3+ hardware also gets `amsdu`, `rtqm`, and `rro`.

## Dependencies

The file depends on seq_file/debugfs, public WED types, `mtk_wed.h`, and `mtk_wed_regs.h`. It uses WED accessors from `mtk_wed.h`, which depend on an attached `struct mtk_wed_device` and configured ring pointers for WPDMA ring reads.

## Integration Points

- `mtk_wed_add_hw()` calls `mtk_wed_hw_add_debugfs()` after creating each `struct mtk_wed_hw`.
- `mtk_wed_exit()` removes `hw->debugfs_dir`.
- The register lists mirror setup/reset paths in `mtk_wed.c`, making them a runtime diagnostic interface for WED DMA and WLAN ring integration.

## Risks

- Debugfs reads are not synchronized with WED attach/detach/reset; output can be transient or partially stale.
- `regval` is writable and can modify arbitrary WED registers selected by `regidx`, so it is a powerful debug-only control surface.
- Some register arrays are version-specific; reading v3-only registers on unsupported hardware is avoided by file creation, but shared `rxinfo` still branches by version.
- The dump is raw register output with minimal decoding; interpreting failures requires matching offsets to WED hardware documentation and setup code.

## Test/Build Signals

- Built only when both `CONFIG_NET_MEDIATEK_SOC_WED` and `CONFIG_DEBUG_FS` are enabled.
- Runtime check: `/sys/kernel/debug/wed0/txinfo` should exist after WED hardware registration, with `rxinfo` on v2/v3 and `amsdu`, `rtqm`, `rro` on v3+.
- Useful validation includes reading dumps before/after WED start, during traffic, and after reset to confirm ring indexes, MIB counters, and error status changes.
