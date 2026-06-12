# Research: sources/linux/drivers/nfc/nxp-nci/firmware.c

## Purpose
Implements NXP NCI firmware download for the generic core. It loads a firmware file, switches the physical layer into firmware mode, chunks firmware frames to fit transport payload limits, computes the firmware protocol CRC, waits for controller responses, and reports completion.

## Important APIs/data structures
Public functions are `nxp_nci_fw_download()`, `nxp_nci_fw_work()`, `nxp_nci_fw_recv_frame()`, and `nxp_nci_fw_work_complete()`. `struct nxp_nci_fw_info` tracks firmware name, firmware object, byte cursor, frame size, bytes written, completion, work item, and command result. Local helpers include `nxp_nci_fw_crc()`, `nxp_nci_fw_send_chunk()`, status mapping, and CRC checking.

## Control flow
Firmware download validates PHY support and firmware name, requests the image, switches to `NXP_NCI_MODE_FW`, initializes cursor state, and schedules firmware work. The worker sends the next frame or chunk; first frame bytes encode frame length, then chunks are wrapped with a two-byte header, payload, and two-byte CRC. Non-reset commands wait up to 30 seconds for `cmd_completion`. IRQ-side transport code calls `nxp_nci_fw_recv_frame()`, which completes the wait, validates response CRC/status, frees the skb, and reschedules work. Completion returns to cold mode, releases firmware, and calls `nfc_fw_download_done()`.

## Dependencies
Depends on Linux firmware loading, completions, workqueues, unaligned big-endian access, NCI skb allocation, and PHY `set_mode`/`write` callbacks. The I2C transport supplies firmware-mode receive frames.

## Integration points
Exposed through the NCI `.fw_download` operation in `core.c`. `i2c.c` routes IRQ frames to this file when `info->mode == NXP_NCI_MODE_FW`, and reports hard I2C errors by passing a NULL skb.

## Risks
Firmware frame lengths and cursor arithmetic trust the firmware blob format; bad lengths can produce `-EMSGSIZE`, but continued pointer movement should be reviewed when formats change. `nxp_nci_fw_recv_frame()` calls `complete()` before setting `cmd_result`, relying on scheduling/order such that the worker sees the final result after wakeup. Long crypto operations justify a 30 second timeout, so tests must allow slow firmware responses.

## Test/build signals
Build requires firmware support and `nxp-nci.h`. Runtime signals are successful `nfc_fw_download_done()`, mode transitions to firmware and cold, response CRC success, mapped error codes for failed firmware commands, and no timeout after non-reset commands.
