# Research: sources/linux/drivers/input/touchscreen/usbtouchscreen.c

## Purpose
This file is a multiprotocol USB touchscreen driver for many legacy single-touch USB controllers, with a small amount of controller-specific initialization and packet parsing behind a common URB-to-input pipeline.

## Important APIs/Data Structures
- `struct usbtouch_device_info` describes coordinate ranges, report size, pressure range, optional variable-packet parser, and optional alloc/init/exit/read hooks.
- `struct usbtouch_usb` stores USB buffers, URB, input device, selected protocol descriptor, PM state, parser buffer, and last decoded touch fields.
- Per-device `*_read_data()` functions decode eGalax, EasyTouch, PanJit, 3M/MicroTouch, ITM, eTurboTouch, Gunze, DMC, IRTOUCH, IdealTEK, General Touch, GoTop, JASTEC, Zytronic, Nexio, Elo, and E2I packet formats.
- `usbtouch_process_pkt()` and `usbtouch_process_multi()` convert decoded packets into input events.
- `usbtouch_probe()`, `usbtouch_irq()`, suspend/resume, and disconnect provide the common USB driver lifecycle.

## Control Flow
Probe selects a `usbtouch_device_info` from the USB id table, finds an interrupt or bulk IN endpoint, allocates DMA buffers and URB, configures input axes, runs optional protocol allocation and initialization, registers input, and starts always-on URBs for devices that require them. URB completion decodes one or more packets, reports `BTN_TOUCH`, X/Y, optional pressure, and resubmits the URB. Open/close submit or kill URBs unless the protocol is marked `irq_always`.

## Dependencies
The driver depends on USB core, USB autosuspend, input core, HID interface class filtering for some eGalax devices, module parameters `swap_xy` and `hwcalib_xy`, and many Kconfig-controlled protocol blocks.

## Integration Points
The USB device id table maps vendor/product/interface matches to protocol descriptors. The 3M path exposes a firmware revision sysfs attribute. Runtime integration with PM happens through `supports_autosuspend`, `needs_remote_wakeup`, and reset-resume reinitialization.

## Risks
The file multiplexes many protocols behind shared state, so report-size or packet-length mistakes can corrupt parsing for variable-length devices. Some devices require control/bulk initialization sequences and timing delays. `irq_always` devices consume USB bandwidth even when the input node is closed.

## Test/Build Signals
Build coverage should include several `CONFIG_TOUCHSCREEN_USB_*` variants, especially one fixed-size and one `MULTI_PACKET` protocol. Runtime signals include successful endpoint discovery, input registration, URB resubmission after events, autosuspend/resume behavior, and protocol-specific sysfs visibility for 3M devices.
