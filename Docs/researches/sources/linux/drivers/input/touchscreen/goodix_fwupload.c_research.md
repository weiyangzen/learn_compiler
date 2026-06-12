# Research: sources/linux/drivers/input/touchscreen/goodix_fwupload.c

## Purpose
`goodix_fwupload.c` adds firmware upload support for classic Goodix controllers that boot without persistent firmware. It verifies firmware blobs, uploads code into SRAM banks, starts the firmware, answers runtime firmware requests, sends main-clock data, and preserves backup reference data.

## Important APIs/Data Structures
The file implements `goodix_firmware_check()`, `goodix_handle_fw_request()`, and `goodix_save_bak_ref()` declared in `goodix.h`. `struct goodix_fw_header` describes blob metadata. Helpers include `goodix_firmware_verify()`, `goodix_enter_upload_mode()`, `goodix_firmware_upload()`, `goodix_prepare_bak_ref()`, and `goodix_send_main_clock()`.

## Control Flow
Probe in `goodix.c` calls `goodix_firmware_check()`, which reads the `firmware-name` property and uploads firmware when present. Upload verifies exact size and checksums, resets without final interrupt sync, holds SS51/DSP, disables watchdog/cache paths, selects SRAM banks, writes four main sections plus DSP section, starts firmware, and syncs interrupt. During event reads, `goodix_handle_fw_request()` checks the request register and responds with config, backup reference, reset/reupload, or main-clock data, then acknowledges. Suspend calls `goodix_save_bak_ref()` to read calibration backup when firmware reports it valid.

## Dependencies
It depends on the Goodix I2C/reset/config helpers, firmware loader, I2C, and device properties.

## Integration Points
This file has no module registration of its own; it is an implementation companion for `goodix.c`. Firmware files are requested as `goodix/<firmware-name>`, and config reload uses the main driver’s `ts->config`.

## Risks
Firmware upload requires IRQ-pin access; boards without controllable reset/IRQ pins cannot use it. Firmware blob size and checksum are strict. Backup-reference length is derived from config fields, so invalid config can affect allocation/writes. Runtime firmware requests occur during input-event polling and can mask real input reads.

## Test/Build Signals
Build succeeds when these non-static symbols resolve against `goodix.c`. Runtime logs report firmware size/checksum errors, upload-mode failures, firmware PID/VID, missing IRQ-pin access, and unknown request codes.
