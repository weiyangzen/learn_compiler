# Research: sources/linux/drivers/comedi/drivers/usbdux.c

## Purpose
This file implements the Comedi USB driver for the Stirling/ITL USB-DUX devices. It supports analog input, analog output, digital I/O, counters, and high-speed-only PWM, including firmware upload and the USB isochronous/bulk transport needed to talk to the FX2-based hardware.

## Important APIs/data structures
- `struct usbdux_private` owns runtime state: URB arrays, command buffers, single-shot buffers, timing counters, PWM state, and a mutex protecting command submission.
- Range tables `range_usbdux_ai_range` and `range_usbdux_ao_range` define the user-visible analog ranges.
- AI path: `usbdux_ai_cmdtest()`, `usbdux_ai_cmd()`, `usbdux_ai_inttrig()`, `usbdux_ai_cancel()`, `usbduxsub_ai_handle_urb()`, `usbduxsub_ai_isoc_irq()`.
- AO path: `usbdux_ao_cmdtest()`, `usbdux_ao_cmd()`, `usbdux_ao_inttrig()`, `usbdux_ao_cancel()`, `usbdux_ao_insn_read()`, `usbdux_ao_insn_write()`, `usbduxsub_ao_handle_urb()`.
- DIO/counter/PWM paths: `usbdux_dio_insn_bits()`, `usbdux_counter_read()`, `usbdux_counter_write()`, `usbdux_pwm_config()`, `usbdux_pwm_start()`, `usbdux_pwm_cancel()`, `usbduxsub_pwm_irq()`.
- Firmware and lifetime helpers: `usbdux_firmware_upload()`, `usbdux_alloc_usb_buffers()`, `usbdux_free_usb_buffers()`, `usbdux_auto_attach()`, `usbdux_detach()`.

## Control flow
Probe enters via `usbdux_usb_probe()`, which delegates to `comedi_usb_auto_config()` and then `usbdux_auto_attach()`. Auto-attach allocates private state, decides between full-speed and high-speed buffer counts, sets alternate interface 3, uploads firmware, allocates subdevices, and wires each subdevice to either instruction handlers or asynchronous command handlers. Runtime command flow is mutex-guarded: instruction reads/writes send synchronous bulk commands, while asynchronous AI/AO/PWM use preallocated URBs and completion callbacks that push data into Comedi buffers, check end-of-acquisition conditions, and resubmit URBs until cancel/error/EOA. Detach clears interface data, kills active URBs, frees buffers, and destroys the mutex.

## Dependencies
- Comedi USB core: `comedi_usb_auto_config()`, `comedi_load_firmware()`, `comedi_alloc_subdevices()`, `comedi_buf_write_samples()`, `comedi_handle_events()`, trigger-validation helpers, and range helpers.
- Linux USB APIs: `usb_bulk_msg()`, `usb_submit_urb()`, `usb_kill_urb()`, `usb_control_msg()`, pipe helpers, alternate-setting selection.
- Device firmware asset: `usbdux_firmware.bin`.

## Integration points
- Exposes a `struct comedi_driver usbdux_driver` plus a matching `struct usb_driver usbdux_usb_driver`.
- Binds USB IDs `0x13d8:0x0001` and `0x13d8:0x0002`.
- Integrates with Comedi subdevice semantics for AI, AO, DIO, counter, and PWM operations, including readback allocation for AO.
- Uses USB endpoint layout assumptions directly: bulk pipes 1/8, isoch IN pipe 6, isoch OUT pipe 2, PWM bulk OUT pipe 4.

## Risks
- Timing logic depends on USB speed, channel count, and frame/microframe quantization; changes in timing constraints can silently degrade sample cadence if not reflected in `*_cmdtest()` and runtime timer calculations.
- The driver uses shared command buffers and transport state guarded by a single mutex; missed locking around new paths would create hard-to-debug cross-subdevice races.
- Firmware upload, alternate-setting selection, and transport pipe assumptions are all hard requirements. Any board/firmware variation that changes endpoint behavior will fail early or mis-handle data.
- Several error paths stop URBs after transport failure; correctness depends on completion handlers and stop helpers not double-unlinking or leaving `*_cmd_running` stale.

## Test/build signals
- Build signals: `MODULE_FIRMWARE(USBDUX_FIRMWARE)`, `MODULE_DEVICE_TABLE(usb, ...)`, and the `module_comedi_usb_driver()` macro confirm it builds as a normal Comedi USB module.
- Runtime positive signals: successful auto-attach implies alternate-setting switch, firmware load, buffer allocation, and subdevice registration all succeeded.
- Runtime failure signals are explicit `dev_err()` messages for firmware upload failures, bad URB resubmissions, and transport errors during PWM or async acquisition.
