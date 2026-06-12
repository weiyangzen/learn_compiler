# Research: sources/linux/sound/soc/intel/avs/messages.c

## Purpose
`messages.c` implements the AVS firmware IPC command wrappers declared in `messages.h`. It turns driver-level operations such as boot setup, module/library loading, pipeline lifecycle, module instance management, large runtime-parameter transfer, firmware/hardware configuration queries, peak-volume updates, logging, and probe routing into packed mailbox messages sent through `avs_dsp_send_*()` helpers.

## Important APIs/data structures
- Public IPC wrappers include `avs_ipc_set_boot_config()`, `avs_ipc_load_modules()`, `avs_ipc_unload_modules()`, `avs_ipc_load_library()`, pipeline create/delete/state helpers, module init/delete/bind/unbind helpers, `avs_ipc_set_large_config()`, `avs_ipc_get_large_config()`, power-management helpers, configuration getters/setters, peakvol runtime-parameter helpers, debug logging helpers, and debug probe helpers.
- Message headers are built with `union avs_global_msg` and `union avs_module_msg` from `messages.h`.
- Large binary payloads use `struct avs_tlv`, `AVS_MAILBOX_SIZE`, and firmware runtime parameter IDs.
- Reply parsing uses `struct avs_ipc_msg`, `union avs_reply_msg`, `struct avs_fw_cfg`, `struct avs_hw_cfg`, `struct avs_mods_info`, and module-specific payload structs.

## Control flow
- Small operations build a zeroed `avs_ipc_msg`, populate the packed header fields, optionally attach a payload, and call `avs_dsp_send_msg()`, `avs_dsp_send_msg_timeout()`, `avs_dsp_send_rom_msg()`, or `avs_dsp_send_pm_msg()`.
- `avs_ipc_set_large_config()` splits payloads into mailbox-sized chunks. The first chunk carries total size with `init_block=1`; subsequent chunks carry byte offsets; the last chunk sets `final_block=1`.
- `avs_ipc_get_large_config()` allocates a mailbox buffer, sends a get request, reallocates the buffer to the firmware-reported reply size, and returns ownership to the caller.
- `avs_ipc_get_fw_config()` and `avs_ipc_get_hw_config()` walk TLV streams and fill driver-side config structs, ignoring known but unused TLVs and logging unknown ones.
- Peak-volume helpers either set/get single parameter blocks or build a TLV batch under `AVS_VENDOR_CONFIG` for per-channel volume/mute updates.
- Probe helpers are compiled only under `CONFIG_DEBUG_FS`; they resolve the probe module ID dynamically and use large-config IPCs for DMA attachment and probe-point routing.

## Dependencies
- Depends on `avs.h` for `struct avs_dev`, IPC transport functions, and device logging.
- Depends on `messages.h` for all firmware ABI constants and packed payload definitions.
- Uses Linux allocation helpers (`kzalloc`, `krealloc`, `kfree`), varargs, time (`ktime_get()`), and kernel error codes.
- Debug/probe entry points depend on module metadata helpers such as `avs_get_module_id()`.

## Integration points
- Called by path creation, PCM lifecycle, debug logging, probe extraction, firmware boot/load code, and power-management code.
- `avs_module_info_init()` in `utils.c` consumes `avs_ipc_get_modules_info()` output.
- `path.c` calls module/pipeline create, bind, state, copier sink-format, peakvol, and init-config IPC helpers.
- Platform files (`tgl.c`, `skl.c`, `mtl.c`, `ptl.c`) use configuration and PM IPC helpers indirectly through DSP ops.

## Risks
- Firmware ABI packing is exact; bitfield layout, dword size conversion, and `static_assert()` sizes in `messages.h` must stay aligned with firmware.
- Large config transfer has strict mailbox limits and offset semantics; incorrect size accounting can silently corrupt runtime parameters.
- TLV parsing trusts firmware-provided lengths enough to advance through payloads; malformed firmware responses can produce wrong config state or allocation failures.
- `avs_ipc_get_modules_info()` returns the raw allocated payload to callers; callers must free it when replacing module metadata.
- Debug probe functions rely on a valid probe module ID; a negative ID is stored in an unsigned local in several helpers if lookup fails.

## Test/build signals
- Compile coverage should include both normal and `CONFIG_DEBUG_FS` builds because probe/log IPC functions are conditional.
- Runtime signals include successful firmware boot, module/library loading, topology path creation, peak-volume controls, and debug probe attach/connect operations.
- Error paths should be visible through `dev_err()` messages such as `get fw cfg failed`, `set fw cfg failed`, and IPC wrapper caller logs.
- ABI regressions are caught early by `static_assert()` checks in `messages.h` and by firmware rejecting malformed IPC requests.
