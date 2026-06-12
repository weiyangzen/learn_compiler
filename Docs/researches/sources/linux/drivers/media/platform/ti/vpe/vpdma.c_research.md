# Research: sources/linux/drivers/media/platform/ti/vpe/vpdma.c

## Purpose

`vpdma.c` is a helper library for the TI VPDMA engine used by the VPE and VIP media drivers. It provides shared data-format tables, descriptor-buffer allocation and DMA mapping, descriptor-list construction/submission, channel cleanup, interrupt-mask helpers, client configuration, and asynchronous firmware loading.

## Important APIs/Data Structures

- Exported format tables `vpdma_yuv_fmts[]`, `vpdma_rgb_fmts[]`, `vpdma_raw_fmts[]`, and `vpdma_misc_fmts[]` map logical VPDMA formats to hardware data-type values and bit depths.
- `struct vpdma_channel_info` and `chan_info[]` map public `enum vpdma_channel` entries to hardware channel numbers and client CSTAT register offsets.
- Register helpers `read_reg()`, `write_reg()`, `read_field_reg()`, and `write_field_reg()` centralize MMIO access to the VPDMA base.
- Buffer APIs: `vpdma_alloc_desc_buf()`, `vpdma_free_desc_buf()`, `vpdma_map_desc_buf()`, and `vpdma_unmap_desc_buf()`.
- List APIs: `vpdma_create_desc_list()`, `vpdma_reset_desc_list()`, `vpdma_free_desc_list()`, `vpdma_submit_descs()`, `vpdma_list_busy()`, and `vpdma_list_cleanup()`.
- Descriptor builders: `vpdma_add_cfd_block()`, `vpdma_add_cfd_adb()`, `vpdma_add_sync_on_channel_ctd()`, `vpdma_add_abort_channel_ctd()`, `vpdma_add_out_dtd()`, `vpdma_rawchan_add_out_dtd()`, and `vpdma_add_in_dtd()`.
- Runtime helpers: `vpdma_hwlist_alloc()`, `vpdma_hwlist_get_priv()`, `vpdma_hwlist_release()`, list IRQ helpers, background-color and line-mode setters, frame-start-event setters, and `vpdma_dump_regs()`.

## Control Flow

- Drivers create or initialize a `struct vpdma_data` with a platform device, register base, callback, and spinlock, then call `vpdma_load_firmware()` or `vpdma_create()`.
- `vpdma_load_firmware()` requests `vpdma-1b8.bin` asynchronously. `vpdma_firmware_cb()` copies firmware into a DMA buffer, writes `VPDMA_LIST_ADDR`, polls `VPDMA_LIST_ATTR` ready state for up to about one second, invokes the driver callback, then unmaps and frees the firmware buffer.
- Descriptor users allocate a list with `vpdma_create_desc_list()`, append CFD/CTD/DTD records by advancing `list->next`, map the list buffer, and submit with `vpdma_submit_descs()`.
- `vpdma_submit_descs()` checks list busy state, computes list size in 16-byte units, and writes `VPDMA_LIST_ADDR` plus `VPDMA_LIST_ATTR` under `vpdma->lock`.
- Capture paths can reuse existing output descriptors through `vpdma_update_dma_addr()`, which unmaps the list, patches the start address and descriptor-write-back control word, then remaps it.
- Cleanup stops a hardware list through `VPDMA_LIST_ATTR`, optionally builds an abort-list CTD for each channel, submits it, waits for completion, and frees the temporary list.
- Interrupt helpers set, clear, and read list-complete bits in VPDMA list status/mask registers for a selected IRQ bank.

## Dependencies

- Linux DMA mapping, firmware loader, platform-device resource APIs, MMIO, delays, module support, and slab allocation.
- V4L2 rectangle and format concepts for DTD geometry and crop/compose offsets.
- Private descriptor/register definitions from `vpdma_priv.h` and public objects/prototypes from `vpdma.h`.
- Firmware file `vpdma-1b8.bin`.

## Integration Points

- `vip.c` uses raw-channel outbound descriptors, hardware-list allocation, list IRQ helpers, max-size programming, firmware loading, and list cleanup.
- `vpe.c` uses normal channel descriptors for memory-to-memory input/output, CFD uploads for MMR/scaler coefficients, CTD sync descriptors, client CSTAT programming, and firmware-based video-node registration.
- Format tables are exported so other TI VPE/VIP code can reference the same data-type/depth definitions while building V4L2 format tables.
- The firmware callback is driver-supplied, allowing VPE/VIP to defer final registration until VPDMA is ready.

## Risks

- Descriptor list bounds use `WARN_ON()` or `BUG_ON()` after taking `list->next`; callers must allocate enough space for the worst-case descriptor sequence.
- DMA addresses are cast to 32-bit register values, so callers must ensure the device is constrained to 32-bit DMA addresses.
- `vpdma_hwlist_release()` stores `priv = vpdma->hwlist_priv` rather than the released entry, which looks suspicious for callers expecting the per-list private pointer.
- `vpdma_alloc_desc_buf()` checks alignment with a bitwise expression against `VPDMA_DESC_ALIGN`; the constant is a byte alignment, so the test should be interpreted carefully when auditing descriptor alignment.
- `vpdma_list_cleanup()` busy-waits without sleep while waiting for list idle, which can burn CPU if hardware does not complete promptly.
- Firmware loading is asynchronous; users must not assume `vpdma_load_firmware()` means hardware is immediately ready.

## Test/Build Signals

- Build signal: exported symbols must resolve for VPE/VIP users, and `MODULE_FIRMWARE("vpdma-1b8.bin")` should package firmware expectations.
- Probe signal: logs should show firmware request and callback completion before dependent video devices finish registration.
- Runtime signal: successful VPDMA list-complete IRQs, no list-busy submit failures, and correct buffer output indicate descriptor construction and submission are working.
- Debug signal: `vpdma_dump_regs()` and descriptor dump helpers provide register and descriptor visibility when dynamic debug is enabled.
