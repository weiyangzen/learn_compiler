# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_wed.h

## Purpose

`mtk_wed.h` is the private header for MediaTek WED support. It defines WED hardware state, SoC-specific register metadata, WDMA forwarding metadata, inline register accessors, version helpers, and build-time stubs when WED is disabled.

## Important APIs/Data Structures

- `struct mtk_wed_soc_data` captures version-specific register offsets, reset masks, TX ring descriptor size, and WDMA descriptor size.
- `struct mtk_wed_amsdu` stores one AMSDU TX descriptor buffer and its DMA address.
- `struct mtk_wed_hw` stores per-WED hardware state: SoC data, device node, Ethernet pointer, WED/regmap/hifsys/mirror access, WDMA MMIO/physical address, debugfs state, attached public `struct mtk_wed_device`, WO context, AMSDU buffers, PCIe base, flow count, version, IRQ, and index.
- `struct mtk_wdma_info` is filled from netdevice forwarding paths for PPE output toward WDMA/WED.
- Inline helpers classify hardware version and read/write WED, WDMA, WPDMA TX/RX, and txfree rings.
- Public declarations include `mtk_wed_add_hw()`, `mtk_wed_exit()`, `mtk_wed_flow_add()`, `mtk_wed_flow_remove()`, `mtk_wed_fe_reset()`, `mtk_wed_fe_reset_complete()`, and `mtk_wed_hw_add_debugfs()`.

## Control Flow

When `CONFIG_NET_MEDIATEK_SOC_WED` is enabled, this header exposes real WED lifecycle and flow-control APIs implemented in `mtk_wed.c`. When disabled, it provides no-op or `-EINVAL` stubs so callers can compile without conditional code. Register accessors are inline wrappers over regmap or MMIO and are used throughout WED setup, debugfs, IRQ, and reset paths.

## Dependencies

It depends on the public `linux/soc/mediatek/mtk_wed.h`, debugfs, regmap, netdevice, and `mtk_wed_regs.h`. It forward declares `struct mtk_eth` and `struct mtk_wed_wo` to avoid broader include cycles.

## Integration Points

- `mtk_wed.c` implements the real API and uses all structures and accessors.
- `mtk_wed_debugfs.c` uses `struct mtk_wed_hw` plus register accessors to dump WED state.
- `mtk_ppe_offload.c` uses `struct mtk_wdma_info` and flow add/remove stubs or real functions.
- Main Ethernet code can call WED lifecycle hooks regardless of config because stubs are available.

## Risks

- Accessors return zero or skip writes when WPDMA ring pointers are absent; this is useful for diagnostics but can hide missing setup if used in control paths.
- `mtk_wed_get_pcie_base()` hardcodes index-to-base mapping for v3+ and defaults unknown indexes to base0.
- The no-op stubs mean builds without WED compile, but runtime behavior differs sharply; callers must not assume WED flow add succeeded unless they check return values.
- `dirname[5]` only fits names like `wed0`; future larger indexes would overflow the naming assumption.

## Test/Build Signals

- With `CONFIG_NET_MEDIATEK_SOC_WED=y/m`, real declarations link against `mtk_wed.o`; without it, stubbed callers should still compile.
- With `CONFIG_DEBUG_FS`, `mtk_wed_hw_add_debugfs()` creates debugfs files; without it, the inline stub suppresses diagnostics.
- Runtime signals include correct register reads through debugfs, WED attach/detach success, and WED flow reference changes through PPE offload.
