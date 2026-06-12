# Research: sources/linux/drivers/media/usb/ttusb-dec/ttusb_dec.c

## Purpose
USB DVB driver for Technotrend/Hauppauge DEC devices. It boots device firmware, sends control commands, receives compressed transport/PVA data over isochronous USB, registers DVB demux/net/frontend interfaces, optionally handles remote control input, and attaches the DEC frontend shim.

## Important APIs/Data Structures
- `struct ttusb_dec` owns USB pipes, DVB adapter/demux/dmxdev/net/frontend, input device, firmware/interface state, URBs, workqueue frame list, PID/filter state, and PES-to-TS converters.
- `struct dvb_filter_pes2ts`, `struct urb_frame`, and `struct filter_info` support stream conversion and bottom-half processing.
- Key paths include `ttusb_dec_send_command`, `ttusb_dec_boot_dsp`, `ttusb_dec_start_iso_xfer`, `ttusb_dec_process_urb`, `ttusb_dec_process_packet`, feed start/stop callbacks, and `fe_send_command`.
- `fe_config` connects `ttusbdecfe.c` frontend operations back to command sending.

## Control Flow
Probe allocates the DEC state, sets the model from USB ID, initializes USB command/interrupt/iso resources, boots DSP firmware, initializes set-top-box mode, registers DVB demux/net/frontend, initializes optional RC input, and stores interface data. URB completions queue frame work; worker context parses packets, optionally converts PVA audio/video PES to TS, and feeds DVB demux callbacks. DVB feed start/stop configures PIDs and starts/stops isochronous transfer. Disconnect unwinds input, DVB, USB, work, and filter resources.

## Dependencies
Depends on Linux USB, firmware, CRC32, input, workqueue/list/spinlock/mutex primitives, and DVB demux/frontend/net APIs. Includes local `ttusbdecfe.h` for frontend attach and command callback configuration.

## Integration Points
Registers `ttusb_dec_driver` with USB IDs for DEC models, creates DVB adapter resources, attaches DVB-T or DVB-S frontend operations through `ttusbdecfe_*_attach`, and can expose remote-control key input when enabled.

## Risks
The driver crosses interrupt URB callbacks, deferred work, DVB feed callbacks, and disconnect. Frame-list ownership and URB buffer lifetime are sensitive. Firmware boot and command framing use checksums/CRC; bad firmware or command errors prevent all higher-level registration. Optional PVA-to-TS conversion can corrupt demux output if packet boundaries are mishandled.

## Test/Build Signals
Build should resolve CRC32, input, DVB, and `ttusbdecfe` symbols. Runtime signals include firmware load/boot success, DVB adapter/frontend registration, stream delivery for TS or PVA modes, remote-control events when `enable_rc` is set, and clean feed stop/disconnect with no pending work leaks.
