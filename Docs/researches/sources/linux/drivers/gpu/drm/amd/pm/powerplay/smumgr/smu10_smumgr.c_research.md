# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu10_smumgr.c

## Purpose

This file implements the SMU manager for SMU10/Raven-family APU PowerPlay support. It provides message transport over MP1 C2P mailbox registers, allocates driver-visible SMU tables for watermarks and DPM clocks, transfers those tables between driver memory and SMU firmware, validates the SMU driver interface version, and exports `smu10_smu_funcs` for the generic `smumgr` dispatcher.

## Important APIs/Data Structures

- `const struct pp_smumgr_func smu10_smu_funcs`: registers SMU10 callbacks for init/fini/start, mailbox messaging, argument readback, and table transfer.
- `struct smu10_smumgr`: private backend state stored in `hwmgr->smu_backend`; it contains `struct smu_table_array smu_tables`.
- `struct smu_table_entry`: each entry tracks table version, size, firmware table id, GPU memory address, CPU mapping, and BO handle.
- `smu10_wait_for_response()`, `smu10_send_msg_to_smc()`, and `smu10_send_msg_to_smc_with_parameter()`: mailbox primitives using MP1 C2PMSG registers.
- `smu10_copy_table_from_smc()` and `smu10_copy_table_to_smc()`: BO-backed table transfer helpers.
- `smu10_smc_table_manager()`: callback used by generic callers to read or write SMU10 tables by `table_id`.

## Control Flow

`smu10_smu_init()` allocates the private backend with `kzalloc_obj()`. It then creates two kernel BOs with `amdgpu_bo_create_kernel()`: one for `Watermarks_t` and one for `DpmClocks_t`. Each table entry receives a version, size, firmware table id (`TABLE_WATERMARKS` or `TABLE_DPMCLOCKS`), GPU memory address, CPU pointer, and BO handle. Allocation failures unwind previously allocated BOs and return `-EINVAL`.

`smu10_start_smu()` asks firmware for the SMU version using `PPSMC_MSG_GetSmuVersion`, stores `hwmgr->smu_version`, and mirrors the firmware version into `adev->pm.fw_version`. It disables the GFXOFF feature on early Raven firmware when required, then calls `smu10_verify_smc_interface()`. Interface validation sends `PPSMC_MSG_GetDriverIfVersion` and accepts `SMU10_DRIVER_IF_VERSION` or one version newer.

SMU messaging follows a fixed pattern: wait for any previous response, clear C2PMSG_90, optionally write the parameter to C2PMSG_82, write the command to C2PMSG_66, wait for a nonzero response, and log if the response is zero. The function still returns 0 after logging mailbox failure, so callers must not infer success solely from the return value.

Table transfer first validates the requested table index, version, and size. For SMU-to-DRAM transfer, it sends high/low driver DRAM address messages, requests `PPSMC_MSG_TransferTableSmu2Dram`, invalidates HDP, and copies from the BO mapping into the caller buffer. For DRAM-to-SMU transfer, it copies caller data into the mapped BO, flushes HDP, sends high/low address messages, and requests `PPSMC_MSG_TransferTableDram2Smu`.

`smu10_smu_fini()` frees both BOs, frees the backend, and clears `hwmgr->smu_backend`.

## Dependencies

This file depends on SOC15 MP1 register definitions and accessors (`RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`), SMU10/Raven message and table definitions (`rv_ppsmc.h`, `smu10_driver_if.h`, `smu10.h`), AMDGPU BO helpers (`amdgpu_bo_create_kernel`, `amdgpu_bo_free_kernel`, HDP flush/invalidate), and generic PowerPlay helpers from `smumgr.h` and `pp_debug.h`.

It also reads APU flags (`AMD_APU_IS_RAVEN`, `AMD_APU_IS_RAVEN2`) and PowerPlay feature masks (`PP_GFXOFF_MASK`) from `struct amdgpu_device`.

## Integration Points

The generic wrappers in `smumgr.c` call into this implementation through `smu10_smu_funcs`. Higher-level PowerPlay code can use `smum_send_msg_to_smc()` and `smum_smc_table_manager()` without knowing the SMU10 mailbox registers or BO layout.

The BO-backed table transfer path is the integration point between driver-managed memory and firmware-managed tables. Firmware is told where the driver table lives using `SetDriverDramAddrHigh/Low`, then table-specific firmware ids select which table is transferred.

## Risks

- `smu10_copy_table_to_smc()` contains a duplicated assertion line for version validation in the inspected source, which would be a compile-time syntax issue unless the local subset intentionally preserves a broken snapshot.
- Mailbox send functions log failures but return 0, so error propagation is weak.
- Table ids are validated only against `MAX_SMU_TABLE`; wrong semantic mapping between local table index and firmware table id would transfer the wrong payload.
- HDP flush/invalidate ordering is required for coherent BO transfers. Removing or moving those calls can produce stale firmware or driver views.
- `smu10_smu_init()` returns `-EINVAL` for allocation failures after BO creation rather than preserving the allocator return code.

## Test/Build Signals

Build signals include successful compilation against SMU10 table definitions and SOC15 MP1 register macros. Runtime signals include successful BO allocation, valid SMU version retrieval, accepted driver interface version, successful GFXOFF gating on old Raven firmware, and correct watermark/DPM clock table round-trips through `smum_smc_table_manager()`.
