# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/kv_smc.c

## Purpose

`kv_smc.c` provides the low-level Kaveri SMU communication helpers used by `kv_dpm.c`. It sends mailbox messages, passes optional parameters, queries enabled DPM masks, enables/disables DPM and BAPM through firmware messages, and reads or writes SMU SRAM through indirect register access.

## Important APIs/Data Structures

- `amdgpu_kv_notify_message_to_smu()` writes a message ID to `mmSMC_MESSAGE_0`, polls `mmSMC_RESP_0`, and returns success or `-EINVAL` for firmware failure responses.
- `amdgpu_kv_dpm_get_enable_mask()` sends `PPSMC_MSG_SCLKDPM_GetEnabledMask` and reads the returned mask from `ixSMC_SYSCON_MSG_ARG_0`.
- `amdgpu_kv_send_msg_to_smc_with_parameter()` writes `mmSMC_MSG_ARG_0` before sending a `PPSMC_Msg`.
- `kv_set_smc_sram_address()` validates alignment and limit, sets `mmSMC_IND_INDEX_0`, and disables indirect auto-increment.
- `amdgpu_kv_read_smc_sram_dword()` reads a 32-bit word from SMU SRAM.
- `amdgpu_kv_smc_dpm_enable()` maps a boolean to `PPSMC_MSG_DPM_Enable` or `PPSMC_MSG_DPM_Disable`.
- `amdgpu_kv_smc_bapm_enable()` maps a boolean to `PPSMC_MSG_EnableBAPM` or `PPSMC_MSG_DisableBAPM`.
- `amdgpu_kv_copy_bytes_to_smc()` copies arbitrary byte ranges to SMU SRAM, handling unaligned leading/trailing bytes with read-modify-write and converting full dwords to the SMU big-endian address space.

## Control Flow

Most callers in `kv_dpm.c` either send a firmware command directly or write prepared DPM table bytes to the SRAM address discovered from the SMU firmware header. For SRAM writes, `amdgpu_kv_copy_bytes_to_smc()` first rejects ranges beyond the caller-supplied limit, then handles an unaligned start, writes aligned four-byte chunks, and finally handles a partial tail. Each dword access goes through `kv_set_smc_sram_address()`.

Mailbox control is synchronous: a message write is followed by a microsecond polling loop bounded by `adev->usec_timeout`. The helper treats nonzero response as completion and maps explicit failure responses to `-EINVAL`.

## Dependencies

- Includes `amdgpu.h` for device state, register helpers, delays, and timeout fields.
- Includes `cikd.h`, `smu/smu_7_0_0_d.h`, and `smu/smu_7_0_0_sh_mask.h` for SMU register addresses and masks.
- Includes `kv_dpm.h`, which brings in `ppsmc.h` and declares the helper functions.

## Integration Points

`kv_dpm.c` depends on these helpers for almost all firmware interaction: DPM enable/disable, BAPM, CAC/ULV/media/NB messages, forced-level commands, enabled-mask queries, firmware-header reads, and DPM table uploads. The SMU helper layer is intentionally narrow and Kaveri-specific; it does not parse policy, select levels, or know SMU table layouts.

## Risks

- `amdgpu_kv_notify_message_to_smu()` does not explicitly report timeout when response remains zero unless the final value is not an error code; callers may see success even if firmware did not acknowledge in the expected way.
- SRAM writes require correct endianness. Full dword writes are assembled big-endian; leading/trailing read-modify-write logic must preserve neighboring firmware bytes.
- `kv_set_smc_sram_address()` requires four-byte aligned base addresses for dword accesses; callers that pass invalid offsets receive `-EINVAL`.
- All SRAM access relies on the caller-provided limit. Passing an overly large limit weakens bounds checking.

## Test/Build Signals

Build signals include register macro availability, `PPSMC_Msg` typing, and prototypes matching `kv_dpm.h`. Runtime validation should watch for `-EINVAL` returns from SMU message or SRAM access paths, DPM table upload failures in `kv_dpm_enable()`, and incorrect enabled masks during forced high/low level operations.
