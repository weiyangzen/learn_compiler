# Research: sources/linux/sound/soc/intel/atom/sst/sst_loader.c

## Purpose
This file implements firmware image caching, validation, parsing, copying into DSP memories, DSP reset/start, post-download DCCM configuration, and firmware boot waiting for Atom SST.

## Important APIs/Data Structures
- `memcpy32_toio()` and `memcpy32_fromio()` wrap 32-bit I/O memory copies.
- `intel_sst_reset_dsp_mrfld()` and `sst_start_mrfld()` control DSP reset/runstall bits through the CSR register.
- `sst_validate_fw_image()`, `sst_parse_module_memcpy()`, and `sst_parse_fw_memcpy()` validate `$SST` firmware and build a list of memory copies.
- `sst_cache_and_parse_fw()`, `sst_firmware_load_cb()`, and `sst_request_fw()` manage firmware memory caching.
- `sst_post_download_mrfld()` writes DDR base and BSS reset information into DRAM/DCCM.
- `sst_load_fw()` performs the reset, memory copy, start, and wait-for-init sequence.

## Control Flow
Firmware is requested asynchronously during context init or synchronously on first power if not cached. The loader copies firmware into `ctx->fw_in_mem`, validates the header signature and size, parses module/block headers, and appends copy operations for IRAM, DRAM, or DDR blocks. `sst_load_fw()` creates a firmware-download wait block, raises CPU latency QoS, resets the DSP, executes all memory copies, writes DCCM config, starts the DSP, waits for firmware init completion via IPC, restores QoS, frees the block, and marks firmware running.

## Dependencies
The file depends on Linux firmware APIs, I/O memory helpers, PM QoS, SST firmware header definitions in `sst.h`, IPC constants in `sst-mfld-dsp.h`, and block/wait helpers from `sst_ipc.c` and `sst_pvt.c`.

## Integration Points
`sst_drv_interface.c` calls `sst_load_fw()` on runtime power-up. `sst_context_init()` schedules `sst_firmware_load_cb()`. `sst_ipc.c` wakes the firmware-download block when `IPC_IA_FW_INIT_CMPLT_MRFLD` arrives. `sst.c` uses the memcpy wrappers for PM save/restore.

## Risks
Firmware parser trusts module/block sizes enough to walk memory with pointer arithmetic; malformed firmware could trigger parse failures or bounds issues if validation is incomplete. `sst_load_fw()` sets `SST_FW_RUNNING` at the end even after some error paths, which requires scrutiny. Memory copy sizes are divided by four, assuming 32-bit alignment. The debug string in `sst_start_mrfld()` contains noisy text.

## Test/Build Signals
Runtime signals include successful firmware request, valid signature/size, no parse errors, firmware init IPC, firmware version sysfs value, and playback starting after runtime power. Failures appear as `InvalidFW sign/filesize mismatch`, `wrong ram type`, `FW download fail`, or firmware init timeout logs.
