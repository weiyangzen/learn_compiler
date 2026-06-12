# Research: sources/linux/drivers/dma/ste_dma40_ll.h

## Purpose
This header defines the DMA40 low-level register map, bitfield encodings, and linked-list item layouts used by the implementation files. It is the hardware contract layer between the generic channel logic in `ste_dma40.c` and the register/descriptor construction helpers in `ste_dma40_ll.c`.

## Important APIs/Data Structures
- Register and bitfield macros cover physical channel registers (`D40_CHAN_REG_*`), global controller registers (`D40_DREG_*`), event-line mapping helpers, and logical-channel memory layouts (`D40_MEM_LCSP*`).
- `struct d40_phy_lli` models one physical linked-list entry as the four standard channel registers (`cfg`, `elt`, `ptr`, `lnk`). The comment emphasizes 16-byte alignment because hardware fetches these entries directly.
- `struct d40_log_lli`, `struct d40_log_lli_bidir`, and `struct d40_log_lli_full` model the logical-channel descriptor formats used in LCLA/LCPA memory.
- `struct d40_def_lcsp` stores the default logical-channel source and destination configuration words that `ste_dma40.c` caches per channel.
- `enum d40_lli_flags` defines descriptor-construction modifiers such as address increment, terminal interrupt, cyclic mode, and last-link handling.
- Function prototypes expose the entire low-level API: `d40_phy_cfg()`, `d40_log_cfg()`, `d40_phy_sg_to_lli()`, `d40_log_sg_to_lli()`, `d40_log_lli_lcpa_write()`, and `d40_log_lli_lcla_write()`.

## Control Flow
This file is declarative, but it shapes all execution paths that touch hardware:
1. `ste_dma40.c` picks logical or physical operation.
2. `ste_dma40_ll.c` uses these macros and structs to encode transfer descriptors.
3. `ste_dma40.c` writes the resulting register words or LCPA/LCLA memory into hardware during `d40_desc_load()`.

## Dependencies
- Depends on the public channel configuration definitions from `ste_dma40.h`.
- Consumed by both `ste_dma40.c` and `ste_dma40_ll.c`.
- Relies on common Linux DMA types (`dma_addr_t`, `struct scatterlist`) in its function prototypes.

## Integration Points
- Descriptor pools in `struct d40_desc` embed pointers to the LLI structures defined here.
- PM backup/restore, channel start, and IRQ completion logic in `ste_dma40.c` all interpret controller state using the register offsets and masks from this header.
- Logical transfer setup uses `struct d40_log_lli_full` to address the SRAM-backed LCPA layout.

## Risks
- The file exposes a large hardware-specific surface. Any mismatch between these constants and the underlying silicon revision would corrupt channel programming or interrupt handling.
- Alignment requirements are strict (`D40_LLI_ALIGN`, LCPA/LCLA layout comments); callers that violate them risk hardware fetch failures or silent bad transfers.
- The prototype comment for `d40_log_cfg()` uses `lcsp2`, while the implementation uses `lcsp3`; callers rely on the actual implementation signature, so documentation drift is visible here.

## Test/Build Signals
- Compile-time consistency is important because every DMA40 source file includes this header.
- Runtime signals come indirectly from successful probe, correct interrupt clearing, correct residue reporting, and descriptor execution; all of those depend on these register encodings being correct.
