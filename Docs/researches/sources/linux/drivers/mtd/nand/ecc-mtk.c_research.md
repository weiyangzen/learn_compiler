# Research: sources/linux/drivers/mtd/nand/ecc-mtk.c

## Purpose

This file implements the MediaTek NAND ECC controller driver. It exposes helpers used by MediaTek NAND controllers to configure, enable, disable, wait for, encode with, and read statistics from a hardware ECC block.

## Important APIs/Data Structures

- `struct mtk_ecc` stores device, capability table, MMIO registers, clock, completion, mutex, active sector mask, and temporary parity buffer.
- `struct mtk_ecc_caps` describes SoC-specific error masks, strength tables, register offsets, mode shift, parity-bit width, and page IRQ behavior.
- Exported helpers include `of_mtk_ecc_get`, `mtk_ecc_release`, `mtk_ecc_enable`, `mtk_ecc_disable`, `mtk_ecc_wait_done`, `mtk_ecc_encode`, `mtk_ecc_get_stats`, `mtk_ecc_adjust_strength`, and `mtk_ecc_get_parity_bits`.
- Compatibility tables cover `mediatek,mt2701-ecc`, `mt2712-ecc`, `mt7622-ecc`, and `mt7986-ecc`.

## Control Flow

- Probe allocates `struct mtk_ecc`, selects capabilities from OF match data, allocates the maximum parity buffer, maps registers, gets the clock, sets a 32-bit DMA mask, requests the IRQ, initializes the mutex, and stores driver data.
- `of_mtk_ecc_get` resolves `nand-ecc-engine` or legacy `ecc-engine`, finds the platform device, enables the clock, initializes hardware idle state, and returns the ECC handle.
- `mtk_ecc_enable` locks the controller, waits for idle, programs encode or decode registers from `struct mtk_ecc_config`, enables interrupts when needed, and starts the selected operation.
- The IRQ handler completes when the encoder IRQ fires or the decoder reports all requested sectors done.
- `mtk_ecc_encode` maps the data buffer for DMA, enables encode mode, waits for completion, copies generated parity bytes from hardware registers into the caller buffer, unmaps DMA, and disables the engine.
- `mtk_ecc_get_stats` reads per-sector decode result counters and reports corrected, failed, and maximum bitflip counts.

## Dependencies

- Depends on platform devices, OF phandles, MMIO, clocks, interrupts, DMA mapping, completions, mutexes, and `readl_poll_timeout_atomic`.
- Uses public MediaTek ECC types from `<linux/mtd/nand-ecc-mtk.h>`.
- A consuming NAND controller must supply `struct mtk_ecc_config` and call the exported helpers around its data path.

## Integration Points

- Device tree links NAND controllers to the ECC engine through `nand-ecc-engine` or legacy `ecc-engine`.
- The driver is a platform driver named `mtk-ecc`.
- Power management disables the clock on suspend and re-enables it on resume when `CONFIG_PM_SLEEP` is enabled.
- `mtk_ecc_adjust_strength` lets controllers round requested strengths to supported SoC values.

## Risks

- The lock is acquired in `mtk_ecc_enable` and released only by `mtk_ecc_disable`; callers must always pair them, including timeout/error paths.
- IRQ behavior varies by SoC through `pg_irq_sel` and sector masks.
- DMA is restricted to a 32-bit mask.
- Strength, parity bits, and register layouts are capability-specific; a wrong OF match table entry would silently program incompatible registers.
- The source snapshot contains duplicated assignments/stat increments in a few locations, which should be checked by compile and review.

## Test/Build Signals

- Build signal: `CONFIG_MTD_NAND_ECC_MEDIATEK` should build a platform driver and export the helper symbols.
- Probe signal: a valid OF node should log `probed`; missing clock, IRQ, MMIO, or DMA mask should fail probe.
- Runtime signal: encode operations should complete by IRQ and write parity bytes after the data buffer.
- Decode signal: controller tests should validate `mtk_ecc_get_stats` for corrected and uncorrectable sectors.
