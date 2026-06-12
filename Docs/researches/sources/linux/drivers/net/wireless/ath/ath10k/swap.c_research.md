# Research: sources/linux/drivers/net/wireless/ath/ath10k/swap.c

## Purpose
Implements firmware code-swap setup. Code swap lets target firmware execute with less IRAM by storing selected code segments in host DMA-coherent memory and passing segment metadata back to firmware through BMI.

## Important APIs/Data Structures
Public functions are `ath10k_swap_code_seg_init()`, `ath10k_swap_code_seg_configure()`, and `ath10k_swap_code_seg_release()`. Internal helpers allocate/free `ath10k_swap_code_seg_info` and parse TLV/tail records defined in `swap.h`.

## Control Flow
Initialization checks whether firmware provides `codeswap_data`, allocates DMA-coherent memory sized to the swap binary, parses address/length/value TLVs into the buffer, validates the all-zero magic tail, records the BMI target metadata address, and stores segment info in the firmware file. Configure writes `seg_hw_info` to firmware via `ath10k_bmi_write_memory()`. Release frees coherent memory and clears codeswap fields.

## Dependencies
Depends on ath10k core firmware structures, BMI memory write support, DMA coherent allocation, endian conversion helpers, and debug logging.

## Integration Points
Core/testmode firmware boot paths call initialization before firmware start and configure during BMI boot sequencing. `testmode.c` uses this for UTF firmware when codeswap data is present.

## Risks
The parser must reject malformed lengths to avoid overrun. Only one segment is supported, and max binary length is fixed at 512 KiB. The release function includes a FIXME noting that clearing `codeswap_data`/`codeswap_len` may belong in common firmware cleanup, so ownership is subtle.

## Test/Build Signals
Build coverage comes from firmware loading paths. Runtime signals include successful boot with codeswap firmware, `ATH10K_DBG_BOOT` discovery messages, no invalid TLV warnings, and successful BMI write of segment metadata.
