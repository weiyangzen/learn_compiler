# Research: sources/linux/drivers/net/wireless/ti/wlcore/boot.c

## Purpose
Implements common wlcore firmware boot support: firmware image upload, NVS upload, firmware start/run, static data retrieval, firmware version parsing/validation, mailbox discovery, and event unmasking.

## Important APIs and Data Structures
- Exports `wlcore_boot_upload_firmware`, `wlcore_boot_upload_nvs`, and `wlcore_boot_run_firmware`.
- Internal helpers include `wl1271_boot_set_ecpu_ctrl`, `wlcore_boot_parse_fw_ver`, `wlcore_validate_fw_ver`, `wlcore_boot_static_data`, and `wl1271_boot_upload_firmware_chunk`.
- Uses `struct wl1271_static_data` from `boot.h`, partition tables from `wl->ptable`, firmware byte stream `wl->fw`, NVS data `wl->nvs`, and firmware/mailbox registers.

## Control Flow
Firmware upload reads a big-endian chunk count from `wl->fw`, then for each chunk reads destination and length, validates length, and uploads it in `CHUNK_SIZE` blocks through partitioned memory writes. NVS upload validates legacy or newer NVS size, updates the current MAC address inside NVS bytes, replays register burst writes, aligns the NVS table block, switches to the work partition, and writes data to the command mailbox address.

Running firmware switches to the boot partition, sets ECPU halt/run control, validates the chip ID after boot, polls `REG_INTERRUPT_NO_CLEAR` until init-complete appears, acknowledges it, reads command and event mailbox pointers, retrieves static data, parses and validates firmware version, lets lower-driver static-data handling run, unmasks events, and switches to the work partition.

## Dependencies
- Depends on wlcore IO/partition helpers, event unmasking, firmware identification hooks, NVS structure definitions, and lower-driver-provided minimum firmware versions/static-data length.
- Uses platform data for NVS naming and family metadata.

## Integration Points
Lower drivers call these functions during their chip-specific boot sequence, typically after preparing clocks/registers and before enabling runtime interrupts. `wlcore_boot_static_data` invokes lower-driver hooks through `wlcore_identify_fw` and `wlcore_handle_static_data`.

## Risks
- Firmware image parser trusts the stream after chunk length validation; malformed chunk counts can walk beyond firmware memory if upstream firmware loading does not validate total size.
- Firmware chunks must be 4-byte aligned and <=300000 bytes; violations abort boot.
- NVS parsing is byte-layout sensitive and has legacy compatibility branches that affect 5 GHz enablement.
- Polling init complete can time out or fail on `0xffffffff` hardware-read errors.
- Mailbox pointer setup and event unmasking must happen after firmware init and before runtime event processing.

## Test/Build Signals
- Build validates exported symbols and NVS/static-data struct references.
- Runtime signals include firmware upload logs, NVS size/malformed errors, chip ID match, init-complete polling, firmware version validation logs, mailbox pointer logs, and successful transition to work partition.
