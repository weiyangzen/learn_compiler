# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/paging.c

## Purpose
`paging.c` implements firmware paging setup for older, non-gen2 devices. It allocates DMA-backed blocks for firmware CSS and paged image data, copies the paging sections from the firmware image, sends the paging command to firmware, and frees the blocks when no longer needed.

## Important APIs/data structures
- Exported APIs: `iwl_init_paging()` and `iwl_free_fw_paging()`.
- `fwrt->fw_paging_db[]` stores `struct iwl_fw_paging` descriptors for the CSS block and paging data blocks.
- Paging command structure `struct iwl_fw_paging_cmd` is sent as `FW_PAGING_BLOCK_CMD`.
- Constants from `img.h` define 4 KiB pages, 32 KiB paging blocks, and block-size encoding.

## Control flow
`iwl_init_paging()` skips gen2 devices and images without `paging_mem_size`. Otherwise it calls `iwl_save_fw_paging()` to allocate and fill blocks, then sends `FW_PAGING_BLOCK_CMD`. Any send failure frees the allocated blocks.

Allocation calculates the number of firmware pages, number of 8-page blocks, and number of pages in the last block. It allocates one 4 KiB CSS block at index 0 and one 32 KiB block for each paging group, maps each block for DMA, and records physical addresses.

Filling locates `PAGING_SEPARATOR_SECTION`, copies the following CSS section into block 0, then copies paging data into later blocks. It validates that the last block contains exactly the expected remaining data and that non-last blocks have enough data. Sending shifts DMA addresses by page size and fills `device_phy_addr[]`.

## Dependencies
- Firmware image layout from `struct fw_img` and section offsets in `img.h`.
- Linux page allocator, DMA mapping/sync APIs, and firmware host command structures.
- Transport command sending through `iwl_trans_send_cmd()`.

## Integration points
- Called during firmware/init image loading when CPU2 paging is present.
- `dbg.c` can include paging blocks in dumps when paging dump support is enabled.
- `iwl_free_fw_paging()` is a cleanup path for load failures and runtime teardown.

## Risks
- DMA mapping size uses allocated page order while stored paging size differs for CSS; unmap must match the stored size path used here.
- Section parsing assumes `PAGING_SEPARATOR_SECTION` is present and followed by CSS plus paging data.
- Off-by-one errors in block/page counts would either reject valid firmware or send bad physical addresses.
- Only non-gen2 devices are configured; callers must not expect paging on gen2.

## Test/build signals
- Firmware images with paging should produce debug logs for CSS and each block and successfully send `FW_PAGING_BLOCK_CMD`.
- Negative tests should cover missing separator/sections, oversized CSS, short paging data, DMA allocation failure, and command send failure cleanup.
- Memory leak/DMA debug tooling should verify every allocation/map is freed/unmapped.
