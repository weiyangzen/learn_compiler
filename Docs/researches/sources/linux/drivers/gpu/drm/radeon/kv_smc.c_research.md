# Research: sources/linux/drivers/gpu/drm/radeon/kv_smc.c

## Purpose

`kv_smc.c` implements the low-level Kaveri SMC communication helpers declared in `kv_dpm.h`. It sends firmware messages, reads response/status registers, reads aligned words from SMC SRAM, and copies byte ranges into SMC SRAM while preserving untouched bytes around unaligned starts and ends.

This file is intentionally narrow: it does not decide power policy. It provides bounded register/SRAM operations used by `kv_dpm.c` to enable DPM features and update SMU firmware tables.

## Important APIs/Data Structures

- `kv_notify_message_to_smu(struct radeon_device *rdev, u32 id)` writes `SMC_MESSAGE_0`, polls `SMC_RESP_0` until a response appears or `rdev->usec_timeout` expires, and treats `0xFF`/`0xFE` responses as `-EINVAL`.
- `kv_dpm_get_enable_mask(struct radeon_device *rdev, u32 *enable_mask)` asks the SMU for the SCLK DPM enabled mask and reads `SMC_SYSCON_MSG_ARG_0` on success.
- `kv_send_msg_to_smc_with_parameter(struct radeon_device *rdev, PPSMC_Msg msg, u32 parameter)` writes `SMC_MSG_ARG_0` and then sends a message.
- `kv_set_smc_sram_address()` is the private gatekeeper for SMC SRAM accesses. It rejects unaligned addresses and requests extending past the supplied limit, then programs `SMC_IND_INDEX_0` and clears `AUTO_INCREMENT_IND_0`.
- `kv_read_smc_sram_dword()` reads one aligned dword from SMC SRAM through `SMC_IND_DATA_0`.
- `kv_smc_dpm_enable()` maps a boolean to `PPSMC_MSG_DPM_Enable` or `PPSMC_MSG_DPM_Disable`.
- `kv_smc_bapm_enable()` maps a boolean to `PPSMC_MSG_EnableBAPM` or `PPSMC_MSG_DisableBAPM`.
- `kv_copy_bytes_to_smc()` writes arbitrary byte counts to SMC SRAM with big-endian dword packing and read/modify/write handling for unaligned leading and trailing bytes.

## Control Flow

The message helpers share a common flow:

1. Optional parameter is written to an SMC argument register.
2. `kv_notify_message_to_smu()` writes the message id.
3. The function polls for a nonzero masked response.
4. Firmware error responses return `-EINVAL`; otherwise the helper reports success.

SMC SRAM copy flow is more careful:

1. Reject copies that extend beyond the caller-provided SMC memory limit.
2. If the start address is not dword-aligned, align downward, read the existing dword, merge only the requested leading bytes, and write the merged dword back.
3. Write complete four-byte chunks directly, packing the source bytes as big-endian SMC words.
4. If remaining trailing bytes exist, read the final dword, replace only the high-order bytes covered by the source range, preserve the lower untouched bytes, and write it back.

## Dependencies

- `radeon.h` supplies `struct radeon_device`, `rdev->usec_timeout`, delay helpers, error codes, and MMIO access macros.
- `cikd.h` supplies Kaveri/CIK register definitions such as `SMC_MESSAGE_0`, `SMC_RESP_0`, `SMC_MSG_ARG_0`, `SMC_IND_INDEX_0`, `SMC_IND_DATA_0`, `SMC_RESP_MASK`, `SMC_MSG_MASK`, and `AUTO_INCREMENT_IND_0`.
- `kv_dpm.h` supplies SMC message declarations and includes `ppsmc.h` for `PPSMC_Msg` values.
- The code relies on register access macros `WREG32`, `RREG32`, `WREG32_P`, and `RREG32_SMC`.

## Integration Points

- `kv_dpm.c` calls these helpers during DPM enable/disable, BAPM toggles, NB DPM toggles, media DPM power gating, DPM mask updates, firmware-header parsing, and all SMU table uploads.
- Firmware table upload integration depends on `kv_copy_bytes_to_smc()` honoring the SMU SRAM end limit supplied from `kv_power_info.sram_end`.
- Current enabled-level queries use `kv_dpm_get_enable_mask()` before forcing highest/lowest DPM levels.
- All feature enable paths use SMC message constants from `ppsmc.h`; this file centralizes the handshake behavior so higher-level code does not duplicate polling.

## Risks

- `kv_notify_message_to_smu()` returns success for response values other than `0`, `0xFE`, and `0xFF`. If the firmware defines other failure codes, this helper would not surface them.
- Timeout without response leaves `tmp` as zero and currently returns success unless the final masked response is one of the explicit error values. Callers may assume a message completed when it did not.
- `smc_start_address + byte_count` can overflow a 32-bit unsigned value before the limit comparison if extremely large values are passed.
- `kv_copy_bytes_to_smc()` writes each aligned dword by reprogramming the SRAM address instead of using auto-increment. This is simple but slower and assumes repeated index writes are acceptable.
- The copy helper treats SMC SRAM as big-endian. Any caller passing an already-endian-converted object must match this convention.

## Test/Build Signals

- Compile signal: register macros and `PPSMC_Msg` constants must resolve through `cikd.h` and `kv_dpm.h`.
- Runtime signal: DPM enable should successfully read firmware-header offsets, upload table fields, and receive expected SMU acknowledgements.
- Boundary-test signal: unaligned one-, two-, and three-byte copies should preserve neighboring bytes in the first and last dword.
- Failure signal: `-EINVAL` from these helpers propagates to DPM enable or media power-gating paths and is logged by higher-level `kv_dpm.c` callers.
