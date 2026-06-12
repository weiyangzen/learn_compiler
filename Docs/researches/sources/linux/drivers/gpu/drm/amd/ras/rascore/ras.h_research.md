# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras.h

## Purpose

This header is the central public interface for rascore. It defines common RAS enums, reset causes, block IDs, error types, firmware/system callback contracts, configuration structures, the `ras_core_context`, and exported rascore lifecycle/query/helper APIs.

## Important APIs/Data Structures

- Core enums include `ras_gpu_health_status`, `ras_core_fw_feature_flags`, `ras_block_id`, `ras_ecc_err_type`, `ras_err_type`, `ras_seqno_type`, `ras_seqno_fifo`, `ras_notify_event`, `ras_gpu_status`, and `ras_fw_eeprom_cmd`.
- System callback contracts include `struct ras_mp1_sys_func`, `struct ras_eeprom_sys_func`, `struct ras_nbio_sys_func`, `struct ras_psp_sys_func`, and `struct ras_sys_func`.
- ECC data structures include `struct ras_ecc_count`, `struct ras_bank_ecc`, and `struct ras_bank_ecc_node`.
- Configuration structures include `ras_aca_config`, `ras_mp1_config`, `ras_nbio_config`, `ras_psp_config`, `ras_umc_config`, `ras_eeprom_config`, and aggregate `ras_core_config`.
- `struct ras_core_context` owns core state, device pointer, configuration, subsystem handles, status flags, feature flags, event/sequence state, and subsystem contexts.
- Exported APIs include lifecycle, readiness, sequence, ECC, IRQ, status, translation, GPU memory, safety watermark, reset-lock, notification, and device-info helpers.

## Control Flow

- A platform manager fills `ras_core_config`, calls `ras_core_create()`, runs software and hardware init, and then uses exported helpers for commands, interrupts, ECC updates, and reset handling.
- Rascore calls back into platform code through the function tables in this header for hardware-specific MP1, EEPROM, NBIO, PSP, system notification, GPU memory, and reset-lock behavior.
- Event handling flows through `ras_core_event_notify()` into platform-specific notifier functions while core data structures track RAS status and sequencing.

## Dependencies

- Includes rascore subsystem headers for UMC, ACA, EEPROM, status, process, GFX, command, NBIO, MP1, PSP, log ring, and firmware EEPROM.
- Depends on a platform `ras_sys.h` implementation, which in this subset is AMDGPU's manager wrapper.
- Uses Linux types, bit macros, lists, locks, and subsystem-specific structures declared in included headers.

## Integration Points

- Included by nearly every rascore and manager source in this group.
- Provides the stable boundary between generic rascore implementation and AMDGPU-specific manager backends.
- Command payloads, ACA parsing, EEPROM, NBIO, and process code all use the block/error/status enums defined here.

## Risks

- This header is a broad ABI within the driver; enum value changes can break command payloads, firmware mappings, logs, and platform callbacks.
- `ras_core_context` centralizes ownership across many subsystems, so lifecycle ordering mistakes can leave stale pointers.
- Callback tables must be completely and correctly populated for the enabled hardware features; null or mismatched callbacks surface as runtime failures.

## Test/Build Signals

- Build signal: both rascore and AMDGPU manager layers compile with the shared type definitions.
- Runtime signal: `ras_core_sw_init()`/`hw_init()` succeed, `ras_core_is_ready()` becomes true, and subsystem helpers operate through configured callbacks.
- Failure signal: invalid block IDs, missing callbacks, or unexpected GPU status bits indicate configuration/header contract mismatches.
