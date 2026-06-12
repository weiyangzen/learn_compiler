# Research: sources/linux/drivers/comedi/drivers/usbduxsigma.c

## Purpose
This file implements the Comedi USB driver for USB-DUX-SIGMA hardware. It supports 24-bit analog input, analog output, 24-bit digital I/O, and high-speed-only PWM, while handling firmware upload, isochronous streaming, and device status probing.

## Important APIs/data structures
- `struct usbduxsigma_private` mirrors the USB-DUX state machine: AI/AO URB arrays, PWM URB, command and read buffers, timing counters, high-speed flags, and a mutex.
- `usbduxsigma_ai_cmdtest()`, `usbduxsigma_ai_cmd()`, `usbduxsigma_ai_inttrig()`, `usbduxsigma_ai_handle_urb()`, and `usbduxsigma_ai_urb_complete()` implement asynchronous AI.
- `usbduxsigma_ao_cmdtest()`, `usbduxsigma_ao_cmd()`, `usbduxsigma_ao_insn_write()`, and `usbduxsigma_ao_urb_complete()` implement AO.
- `usbduxsigma_dio_insn_bits()` handles the 24-bit digital bank protocol.
- PWM support lives in `usbduxsigma_pwm_config()`, `usbduxsigma_pwm_start()`, `usbduxsigma_pwm_cancel()`, `usbduxsigma_pwm_pattern()`, and `usbduxsigma_pwm_urb_complete()`.
- Initialization and health-check logic is concentrated in `usbduxsigma_firmware_upload()`, `usbduxsigma_alloc_usb_buffers()`, `usbduxsigma_getstatusinfo()`, `usbduxsigma_auto_attach()`, and `usbduxsigma_detach()`.

## Control flow
Probe flows through `comedi_usb_auto_config()` into `usbduxsigma_auto_attach()`. Auto-attach allocates state, selects URB counts based on USB speed, allocates USB buffers, switches to alternate setting 3, uploads firmware, creates either three or four Comedi subdevices, and finally performs a status read using `usbduxsigma_getstatusinfo()` as a communication sanity check. AI and AO command handlers compute frame/microframe timing, serialize channel selection into device command bytes, then either submit URBs immediately or arm `inttrig`. Completion handlers unpack device data, write samples or output payloads, check EOA/error conditions, and resubmit URBs while the command remains active. Detach kills all active transports and frees every allocated URB buffer.

## Dependencies
- Comedi core for subdevice registration, trigger validation, async buffering, readback allocation, and value munging.
- Linux USB primitives for bulk control paths, isochronous URBs, control-message firmware upload, and alternate-interface selection.
- Firmware asset `usbduxsigma_firmware.bin`.
- Endian helpers and unaligned access helpers because AI data is 24-bit-in-32-bit big-endian.

## Integration points
- Registers as both a Comedi driver and USB driver, binding USB IDs `0x13d8:0x0020`, `0x0021`, and `0x0022`.
- Exposes Comedi AI, AO, DIO, and optional PWM subdevices to user space.
- Depends on a fixed USB endpoint contract: command bulk OUT, response bulk IN, isoch IN/OUT, and PWM bulk OUT.
- Uses a device self-test style integration point by logging `ADC_zero` after `usbduxsigma_getstatusinfo()`.

## Risks
- AI data handling strips the top status byte and assumes the remaining 24 bits are the measurement. Any firmware-side format change would corrupt all readings.
- Timing behavior diverges between full-speed and high-speed modes; interval and scan rounding must stay aligned with hardware reality.
- Shared command buffer usage across AI, AO, DIO, PWM, and status probes makes mutex discipline essential.
- The attach-time health check can fail even after successful firmware load if cabling or command/response sync is wrong, so partial initialization states must remain cleanly unwindable.

## Test/build signals
- Build signals: `MODULE_FIRMWARE(FIRMWARE)`, `MODULE_DEVICE_TABLE(usb, ...)`, and `module_comedi_usb_driver(...)`.
- Runtime positive signals: successful `usbduxsigma_getstatusinfo()` during attach and the resulting `ADC_zero` log.
- Runtime failure signals: explicit `dev_err()` paths for firmware upload failure, URB resubmit failure, and attach-time communication failure.
