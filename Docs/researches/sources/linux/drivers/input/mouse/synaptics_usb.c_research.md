# Research: sources/linux/drivers/input/mouse/synaptics_usb.c

## Purpose

This file implements Synaptics USB pointing-device support for USB touchpads, cPads, touchscreens, sticks, wheelpads, composite devices, and related products. It receives 8-byte interrupt packets and reports touchpad, stick, touchscreen, wheel, and button events through the input subsystem.

## Important APIs/Data Structures

- `struct synusb` stores the USB device/interface, URB, DMA buffer, input device, device kind flags, physical/name strings, and open state.
- Device-kind flags such as `SYNUSB_TOUCHPAD`, `SYNUSB_STICK`, `SYNUSB_TOUCHSCREEN`, `SYNUSB_AUXDISPLAY`, `SYNUSB_COMBO`, and `SYNUSB_IO_ALWAYS` drive capability setup and packet decoding.
- `synusb_report_buttons()`, `synusb_report_stick()`, and `synusb_report_touchpad()` decode packet fields into input events.
- `synusb_irq()` is the interrupt URB completion path; `synusb_open()` and `synusb_close()` manage URB submission.
- USB driver callbacks include `synusb_probe()`, `synusb_disconnect()`, suspend/resume, pre/post reset, reset-resume, and the Synaptics USB ID table.

## Control Flow

- Probe matches a Synaptics vendor/product entry, allocates state, input device, interrupt buffer, and URB, derives endpoint information, configures capabilities according to device kind, and registers the input device.
- On input open, the interrupt URB is submitted unless the device is configured for always-on I/O; on close, the URB is killed or left active depending on flags.
- Each completed interrupt URB validates status, decodes the current packet, emits key/ABS/REL events, syncs the input device, and resubmits the URB.
- Suspend kills active URBs, resume restarts them when needed, and USB reset paths serialize around URB activity to keep the input device coherent.

## Dependencies

- Depends on Linux USB core, interrupt URBs, DMA-capable buffers, input core, and module USB device-table matching.
- Uses locally defined Synaptics USB product IDs and packet-size assumptions (`SYNUSB_RECV_SIZE`).
- The nominal touchpad coordinate ranges mirror Synaptics PS/2 defaults for ABS axis setup.

## Integration Points

- Registers as a USB interface driver with `MODULE_DEVICE_TABLE(usb, synusb_idtable)`.
- Exposes one input device per matched USB interface with capabilities selected from the USB product kind.
- Integrates with USB power-management and reset lifecycles through suspend/resume and pre/post reset callbacks.

## Risks

- Packet interpretation depends on product-kind flags; an incorrect ID-table classification can expose wrong axes or ignore valid packet fields.
- URB lifetime is shared by open/close, disconnect, suspend, and reset paths; missing synchronization can lead to use-after-free or stalled input.
- Composite devices combine touchpad and stick semantics, so button and relative/absolute event routing must remain consistent.
- Devices using `SYNUSB_IO_ALWAYS` can still receive interrupts while userspace has no open handle, so resource and wakeup behavior need care.

## Test/Build Signals

- Build signal: successful module build and USB modalias generation from `synusb_idtable`.
- Probe signal: USB interrupt endpoint discovery, input registration, and expected input name/phys/id values.
- Runtime signal: 8-byte interrupt packets produce touchpad ABS events, stick REL events, wheel events, and correct buttons.
- Power/reset signal: input resumes after USB suspend/resume and reset-resume without duplicate URBs or dead devices.
