# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/paging.h

## Purpose

This header defines the firmware paging layout command used to tell iwlwifi firmware where host-prepared paging blocks reside from the device perspective.

## Important APIs/Data Structures

- `NUM_OF_FW_PAGING_BLOCKS` is 33, representing 32 data blocks plus one CSS block.
- `struct iwl_fw_paging_cmd` contains command flags, a power-of-two block size encoding, block count, and an array of device-visible physical addresses for each paging block.

## Control Flow

During firmware initialization or paging setup, the driver allocates/maps firmware paging blocks, fills `iwl_fw_paging_cmd` with layout metadata and device physical addresses, then sends it to firmware. Firmware uses the described blocks as its paging backing storage.

## Dependencies

The file relies on kernel endian/fixed-width types through the surrounding build. It has no local include dependencies.

## Integration Points

It integrates with firmware loading, DMA mapping, paging-block allocation, and any initialization path that decides whether the loaded firmware image needs paging support.

## Risks

The address array is fixed-size, so `block_num` must not exceed `NUM_OF_FW_PAGING_BLOCKS`. `block_size` is encoded as a power of two, not raw bytes, so callers must use the expected encoding. DMA mapping lifetime must cover firmware use of the paging blocks, although this header only defines the wire layout.

## Test/Build Signals

Compilation confirms the ABI type is available. Runtime signals include successful firmware boot with paging enabled, no firmware paging faults, and correct DMA/address logging around the paging command.
