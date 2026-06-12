# Research: sources/linux/sound/soc/sof/amd/acp-loader.c

## Purpose
Implements ACP firmware block staging, ATU PTE setup, DMA/SHA transfer preparation, DSP runstall release, and signed firmware loading.

## Important APIs/Data Structures
Exports `acp_dsp_block_read()`, `acp_dsp_block_write()`, `acp_get_bar_index()`, `acp_dsp_pre_fw_run()`, `acp_sof_dsp_run()`, and `acp_sof_load_signed_firmware()`. Uses `struct acp_dev_data` DMA buffers and ACP firmware block types.

## Control Flow
Block writes stage IRAM, DRAM, and SRAM sections into coherent DMA buffers. `acp_dsp_pre_fw_run()` programs PTEs, invokes SHA DMA for firmware validation, optionally copies DRAM/SRAM data via ACP DMA, enables cache windows on newer hardware, then frees staging buffers. `acp_sof_dsp_run()` clears runstall registers.

## Dependencies
Depends on PCI DMA allocation, firmware request APIs, ACP DMA helpers in `acp.c`, SOF generic memcpy firmware loader, and ACP register offsets.

## Integration Points
Called by SOF loader through AMD ops `.block_write`, `.block_read`, `.pre_fw_run`, `.run`, and Vangogh signed-firmware override.

## Risks
Page-count math and fixed DRAM/SRAM staging sizes must match firmware layout. Signed-image quirks alter image length and file names.

## Test/Build Signals
Successful boot implies firmware files were found, DMA completed, SHA validation set `DSP_FW_RUN_ENABLE`, and runstall registers were released.
