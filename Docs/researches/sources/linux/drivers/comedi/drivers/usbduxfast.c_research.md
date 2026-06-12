# Research: sources/linux/drivers/comedi/drivers/usbduxfast.c

## Purpose
This file implements the Comedi USB driver for USB-DUX-FAST hardware. It is a high-speed analog-input-focused driver that programs the device’s GPIF state machine for various channel-list shapes, uploads firmware, and streams bulk samples into the Comedi async buffer.

## Important APIs/data structures
- `struct usbduxfast_private` stores the single bulk IN URB, command/data buffers, the ignore-packet counter, async-running flag, and a mutex.
- `usbduxfast_cmd_data()` writes GPIF microprogram fields into the outgoing command buffer.
- Core async path: `usbduxfast_ai_cmdtest()`, `usbduxfast_ai_check_chanlist()`, `usbduxfast_ai_cmd()`, `usbduxfast_ai_inttrig()`, `usbduxfast_ai_interrupt()`, `usbduxfast_ai_handle_urb()`, `usbduxfast_ai_cancel()`.
- Single-shot path: `usbduxfast_ai_insn_read()`.
- Firmware/lifetime path: `usbduxfast_send_cmd()`, `usbduxfast_submit_urb()`, `usbduxfast_upload_firmware()`, `usbduxfast_auto_attach()`, `usbduxfast_detach()`.

## Control flow
Attach begins in `usbduxfast_auto_attach()`, which first rejects non-USB-2.0 devices, allocates private state and buffers, switches to alternate setting 1, uploads firmware, and registers a single AI subdevice. At runtime, `usbduxfast_ai_cmdtest()` validates trigger sources, timing, and strict channel-list constraints. `usbduxfast_ai_cmd()` then translates the requested acquisition mode into a GPIF program by filling state slots in `duxbuf`, sends that program with `SENDADCOMMANDS`, and either starts the bulk URB immediately or defers via `inttrig`. The URB completion path drops a configurable number of initial packets, writes samples into the Comedi buffer, marks EOA on stop-count completion, and resubmits the URB until cancellation or error.

## Dependencies
- Comedi async helpers for trigger validation, byte/sample conversion, remaining-sample limits, and event handling.
- Linux USB core for bulk messaging, URBs, endpoint configuration, and firmware upload.
- Firmware asset `usbduxfast_firmware.bin`.

## Integration points
- Registers both a `comedi_driver` and `usb_driver`, using `comedi_usb_auto_config()` / `comedi_usb_auto_unconfig()`.
- Binds vendor IDs `0x13d8:0x0010` and `0x13d8:0x0011`.
- Exposes one Comedi AI subdevice with command-driven acquisition and instruction-based reads.
- The device-side contract is heavily GPIF-specific: endpoint 4 receives command programs and endpoint 6 returns sample data.

## Risks
- The command generator has distinct logic for channel-list lengths 1, 2, 3, and 16. Unsupported or newly desired layouts require nontrivial GPIF-state changes, not small parameter tweaks.
- Sample timing is expressed in derived 30 MHz “steps”; invalid rounding or stale timing limits would cause either rejected commands or incorrect sample spacing.
- The driver ignores the first `PACKETS_TO_IGNORE` bulk packets to flush stale hardware data. If device behavior changes, the warm-up assumption may either waste good data or fail to purge old data.
- Only one URB is used for streaming, so long callback stalls or repeated resubmit errors can immediately halt acquisition.

## Test/build signals
- Build signals: `MODULE_FIRMWARE(FIRMWARE)` and `MODULE_DEVICE_TABLE(usb, ...)` identify the expected firmware/runtime packaging.
- Runtime positive signals: successful attach requires USB high-speed detection, alternate-setting switch, firmware upload, and AI subdevice setup.
- Runtime failure signals: `dev_err()` logs cover command transport failure, corrupted bulk packet sizes, and URB submission/resubmission errors.
