# Research: sources/linux/drivers/dma/ste_dma40_ll.c

## Purpose
This file converts DMA40 channel configuration plus scatter-gather inputs into hardware-consumable linked-list items for both physical and logical DMA modes. It is the descriptor encoder for the DMA40 driver.

## Important APIs/Data Structures
- `d40_log_cfg()` and `d40_phy_cfg()` build default register words from `struct stedma40_chan_cfg`.
- `d40_phy_sg_to_lli()` expands a scatterlist into one or more `struct d40_phy_lli` entries, using `d40_phy_buf_to_lli()` and `d40_phy_fill_lli()` to split oversized segments and set chaining/interrupt bits.
- `d40_log_sg_to_lli()` performs the logical-mode equivalent by building `struct d40_log_lli` entries with `d40_log_buf_to_lli()` and `d40_log_fill_lli()`.
- `d40_log_lli_lcpa_write()` and `d40_log_lli_lcla_write()` serialize prepared logical descriptors into the LCPA/LCLA memory layout expected by hardware.
- `d40_seg_size()` is the key sizing helper that keeps segment lengths within controller limits while respecting both endpoint widths.

## Control Flow
1. `ste_dma40.c` chooses logical or physical mode and calls either `d40_log_cfg()`/`d40_log_sg_to_lli()` or `d40_phy_cfg()`/`d40_phy_sg_to_lli()`.
2. For physical mode, `d40_phy_sg_to_lli()` walks each SG entry, optionally treats device address zero as incrementing memory, splits the range with `d40_seg_size()`, and emits chained `struct d40_phy_lli` entries with terminal-interrupt flags only on the final segment.
3. For logical mode, `d40_log_sg_to_lli()` emits paired source/destination logical entries without embedding the next-link yet.
4. `d40_log_lli_lcpa_write()` or `d40_log_lli_lcla_write()` later fills in the link relationships and writes the descriptors into SRAM-backed LCPA/LCLA storage.

## Dependencies
- Includes `ste_dma40.h` for channel configuration and `ste_dma40_ll.h` for register encodings and LLI structs.
- Uses DMAEngine buswidth enums, scatterlists, and kernel alignment helpers.
- Is called only from the higher-level DMA40 driver in `ste_dma40.c`.

## Integration Points
- `d40_prep_sg_phy()` and `d40_prep_sg_log()` are the main callers.
- The physical LLIs returned here are pushed directly into channel registers by `d40_phy_lli_load()`.
- The logical LLIs produced here are copied into LCPA/LCLA by `d40_log_lli_to_lcxa()` to drive linked logical transfers.

## Risks
- Alignment enforcement is strict. `d40_phy_fill_lli()` rejects unaligned addresses or segments smaller than the effective burst width, so higher-level callers must have already DMA-mapped and aligned buffers correctly.
- Segment splitting is width-sensitive. Incorrect source/destination width combinations can change the maximum legal chunk size and produce `-EINVAL`.
- Logical-mode address fields only store split address pieces in LCSP words, so any mismatch between address assumptions and hardware interpretation would be hard to diagnose.
- `BUG_ON()` in `d40_log_fill_lli()` means a bad size computation becomes a kernel crash rather than a recoverable error.

## Test/Build Signals
- Build signal: the code is tightly coupled to the definitions in `ste_dma40_ll.h`, so compile errors would surface interface drift quickly.
- Runtime signals: successful SG preparation, correct cyclic reloading, and transfer completion interrupts in `ste_dma40.c` all depend on these helpers producing valid LLIs.
