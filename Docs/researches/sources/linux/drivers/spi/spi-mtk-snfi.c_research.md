# Research: sources/linux/drivers/spi/spi-mtk-snfi.c

## Purpose

This file implements the MediaTek SPI-NAND Flash Interface driver. It exposes a SPI-MEM controller with on-host pipelined ECC integration, supporting generic small MAC transactions plus accelerated SPI-NAND page cache read/program operations through the NFI DMA engine.

## Important APIs/Data Structures

`struct mtk_snand_caps` describes sector size, sector count, FDM/OOB layout, FIFO size, bad-block-marker swap behavior, empty-page handling, status masks, and supported spare sizes. `struct mtk_snand_conf` caches the active page/OOB format. `struct mtk_snand` stores controller/device pointers, clocks, MMIO base, IRQ/completion, caps, MediaTek ECC handles/configuration, NAND ECC engine, current NFI page format, ECC stats, auto-format flag, and a reusable bounce buffer.

The SPI-MEM hooks are `mtk_snand_mem_ops` with `adjust_op_size`, `supports_op`, and `exec_op`, and capabilities advertise ECC support. ECC integration is implemented through `mtk_snfi_ecc_engine_ops`: `init_ctx`, `cleanup_ctx`, `prepare_io_req`, and `finish_io_req`.

Core helpers include `mtk_nfi_reset()`, `mtk_snand_mac_reset()`, `mtk_snand_mac_io()`, `mtk_snand_setup_pagefmt()`, FDM read/write helpers, bad-block marker swap helpers, `mtk_snand_read_page_cache()`, and `mtk_snand_write_page_cache()`.

## Control Flow

Probe matches a MediaTek SNAND compatible, allocates a SPI host, obtains the external MediaTek ECC engine, maps NFI/SNFI registers, enables `nfi_clk`, `pad_clk`, and optional `nfi_hclk`, requests the IRQ, sets a 32-bit DMA mask, switches the controller into SNFI mode, applies optional sampling/latch delay device-tree properties, initializes a default 2 KiB + 64 byte page format, registers an on-host pipelined NAND ECC engine, and then registers a one-chip-select SPI-MEM controller.

Generic SPI-MEM commands that do not match page cache templates are executed by `mtk_snand_mac_io()`, which resets the MAC, packs command/address/dummy/data into GPRAM, triggers the MAC, waits for WIP completion, and reads GPRAM response bytes.

Page read operations call `mtk_snand_read_page_cache()`. In auto-format/ECC mode it derives page offset from the SPI address, configures custom read command, bus width, NFI DMA, and optional ECC decode, waits for the custom-read IRQ and NFI counters, collects ECC statistics, reads FDM/OOB metadata, applies bad-block-marker swaps when required, handles empty pages, and copies requested data from the bounce buffer. Page program operations mirror that path through `mtk_snand_write_page_cache()`, preparing the bounce buffer/FDM metadata, enabling optional ECC encode, issuing custom program load, and waiting for completion counters.

## Dependencies

The driver depends on SPI-MEM, raw NAND and MTD ECC abstractions, MediaTek ECC engine APIs, DMA mapping, IRQ completions, platform/OF probing, common clocks, MMIO polling, and device-tree properties for timing. It includes NAND OOB layout integration through `mtd_set_ooblayout()`.

## Integration Points

Device-tree compatibles are `mediatek,mt7622-snand`, `mediatek,mt7629-snand`, and `mediatek,mt7986-snand`. It integrates with the NAND core by registering `NAND_ECC_ENGINE_INTEGRATION_PIPELINED` on-host ECC and by advertising SPI-MEM ECC capability. SPI-NAND clients use normal SPI-MEM operations; page operations receive hardware acceleration when they match supported read-from-cache or program-load templates.

## Risks

The page-format selection is hardware-specific and depends on spare-size tables; unsupported page/OOB combinations return `-EOPNOTSUPP`. Auto-format mode rewrites address semantics by splitting plane/page address bits from buffer offsets, so address-mask errors would corrupt partial page/OOB transfers. ECC stats must be captured before disabling ECC and propagated only for page reads. Bad-block-marker swaps differ by SoC capability and sector count. DMA buffer lifetime and cleanup paths are complex, especially around read timeout branches. The code contains duplicated assignments/condition lines in a few places, which are harmless in intent but worth preserving awareness during edits.

## Test/Build Signals

Build requires SPI-MEM, MTD/NAND, MediaTek ECC, DMA, OF platform, and clock support. Runtime signals include successful external ECC acquisition, page format initialization, ECC engine registration, no `Failed to reset NFI`, `Timed out waiting`, or DMA timeout errors, correct MTD ECC corrected/failed counters, working raw and ECC page reads/writes, and valid operation across mt7622, mt7629, and mt7986 page/OOB layouts.
