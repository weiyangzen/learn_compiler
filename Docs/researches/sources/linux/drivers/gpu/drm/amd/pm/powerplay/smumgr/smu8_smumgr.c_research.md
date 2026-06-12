# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.c

## Purpose

This file implements the SMU manager for SMU8/Carrizo-Stoney style APUs. It manages MP1 mailbox messaging, scratch/TOC buffer construction, firmware task lists, clock-table download/upload, SMU firmware job execution, MEC firmware programming, and DPM-running detection. It exports `smu8_smu_funcs` for generic PowerPlay dispatch.

## Important APIs/Data Structures

- `const struct pp_smumgr_func smu8_smu_funcs`: callback table for SMU8 init/fini/start, firmware load checking, mailbox messaging, PowerPlay clock-table transfers, and DPM status.
- `struct smu8_smumgr`: private backend with TOC buffer, shared SMU scratch buffer, firmware/driver buffer metadata, scratch entries, TOC indices, and used-byte counters.
- `firmware_list[]`: the firmware entries included in the initial SMU8 TOC load path.
- `smu8_send_msg_to_smc_with_parameter()` / `smu8_send_msg_to_smc()`: mailbox transport through `SMU_MP1_SRBM2P_*` registers with timeout diagnostics.
- `smu8_smu_construct_toc()` and its helpers: build SMU task lists for bootup, VDDGFX save/restore, RLC ARAM save, power profiling, and clock-table initialization.
- `smu8_download_pptable_settings()` / `smu8_upload_pptable_settings()`: move `SMU8_Fusion_ClkTable` between firmware and driver scratch memory.

## Control Flow

`smu8_smu_init()` allocates `struct smu8_smumgr`, creates a 4 KB TOC BO, creates a larger SMU scratch BO sized for RLC scratch/ARAM/DRAM, multimedia power log data, and the fusion clock table, then carves scratch entries out of that buffer using `smu8_smu_populate_single_scratch_entry()`. Each scratch entry records its CPU pointer, GPU address, byte size, and logical firmware/data id.

`smu8_start_smu()` reads the SMU version from the firmware header in MP1 SRAM, logs it, stores it in `hwmgr->smu_version` and `adev->pm.fw_version`, then calls `smu8_request_smu_load_fw()`.

Firmware load flow initializes AMDGPU ucode BOs, populates available firmware entries from CGS, constructs the TOC task graph, clears `UcodeLoadStatus`, sends the TOC buffer address through mailbox messages, runs `PPSMC_MSG_InitJobs`, executes the ARAM and power-profiling jobs, executes the boot initialization job, checks firmware load bits, then programs MEC instruction-cache base registers through `smu8_load_mec_firmware()`.

TOC construction resets the used-task count and initializes all job-list slots to ignore. It then creates task lists for RLC ARAM save, VDDGFX enter save, VDDGFX exit restore, power profiling, bootup firmware load, and clock-table initialization. Stoney-specific branches collapse SDMA1 and MEC_JT2 to SDMA0/MEC_JT1 equivalents.

Clock-table transfer locates the `SMU8_FUSION_CLKTABLE` scratch entry, sends high/low address messages, executes the clock-table job, then sends either `PPSMC_MSG_ClkTableXferToDram` or `PPSMC_MSG_ClkTableXferToSmu`.

`smu8_smu_fini()` frees the TOC and SMU BOs and frees the backend. `smu8_is_dpm_running()` queries feature status and checks `SMU_EnabledFeatureScoreboard_SclkDpmOn`.

## Dependencies

This file depends on SMU8 register headers, SMU8 firmware/TOC schemas (`smu8.h`, `smu8_fusion.h`, `smu_ucode_xfer_cz.h`), Carrizo PPSMC messages (`cz_ppsmc.h`), CGS firmware lookup and register access, AMDGPU BO helpers, GFX8/CP register definitions for MEC programming, and the generic `smumgr` locked-message wrappers.

## Integration Points

`smu8_smu_funcs` lets generic PowerPlay code call SMU8-specific behavior through `smumgr.c`. Firmware discovery integrates with CGS ucode storage, while TOC task construction defines the contract between driver-allocated BOs and SMU firmware jobs. The PowerPlay clock-table transfer callbacks expose the SMU8 fusion clock table to higher-level hwmgr code.

## Risks

- The TOC task graph is index-sensitive. Incorrect `next` fields or job-list indices can cause firmware to run the wrong task chain.
- Scratch buffer carving depends on alignment and aggregate size calculations; an underestimated `smu_buffer.data_size` would overlap entries.
- Stoney special cases for SDMA1 and MEC_JT2 affect firmware masks and task arguments; missing those cases can make firmware load checks fail.
- `smu8_download_pptable_settings()` and upload assume the clock-table scratch entry exists and do not explicitly handle the not-found case before dereferencing the selected index.
- Message waits include timeout diagnostics, but many call sites continue to rely on generic wrappers and firmware response semantics.
- MEC firmware programming writes CP registers directly and must match the firmware image address and cache policy.

## Test/Build Signals

Build coverage requires SMU8, GFX8, CGS, and Carrizo firmware definitions. Runtime signals include successful BO allocation, valid SMU version readback, successful `PPSMC_MSG_InitJobs`, expected firmware load status bits, successful MEC firmware base programming, working clock-table transfer, and positive DPM-running status once SCLK DPM is enabled.
