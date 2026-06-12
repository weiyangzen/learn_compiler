# Research: sources/linux/drivers/net/wireless/ath/ath10k/swap.h

## Purpose
Defines the firmware code-swap binary format and host-side metadata passed to firmware, plus public code-swap lifecycle APIs.

## Important APIs/Data Structures
Constants define max binary length, magic signature size, max hardware segments, and supported segment count. Packed structures are `ath10k_swap_code_seg_tlv`, `ath10k_swap_code_seg_tail`, `ath10k_swap_code_seg_hw_info`, and `ath10k_swap_code_seg_info`; `union ath10k_swap_code_seg_item` overlays TLV and tail parsing.

## Control Flow
No runtime flow is present. The structures guide `swap.c`: TLV items contribute payload bytes to DMA memory, the tail supplies firmware write address, and `seg_hw_info` is written to target memory through BMI.

## Dependencies
Uses kernel endian/DMA types and forward-declares `struct ath10k_fw_file`. Consumers need ath10k core state for allocation and BMI.

## Integration Points
Firmware fetch and boot code store parsed segment information in `ath10k_fw_file`. Testmode and normal boot can initialize, configure, and release code-swap resources through the declared APIs.

## Risks
The packed firmware ABI must not change without firmware agreement. The public constants currently support only one segment even though the hardware info array has space for more; extending this requires parser, allocation, and firmware contract changes.

## Test/Build Signals
Compilation validates consumers. Runtime validation requires firmware images with codeswap sections and confirms target boot succeeds after BMI metadata write.
