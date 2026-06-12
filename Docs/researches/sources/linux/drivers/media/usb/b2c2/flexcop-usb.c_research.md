# Research: sources/linux/drivers/media/usb/b2c2/flexcop-usb.c

## Purpose
This file implements the USB bus backend for B2C2 FlexCop II/IIb/III DVB devices. It provides register, V8 memory, I2C, MAC-address, and isochronous TS transport services to the shared FlexCop core.

## Important APIs/data structures
`struct flexcop_usb` stores USB device/interface, isochronous buffers/URBs, common FlexCop device pointer, temporary TS packet buffer, control-message buffer, and mutex. Important functions include `flexcop_usb_readwrite_dw()`, `flexcop_usb_memory_req()`, `flexcop_usb_i2c_request()`, `flexcop_usb_process_frame()`, `flexcop_usb_transfer_init()`, `flexcop_usb_probe()`, and `flexcop_usb_disconnect()`.

## Control flow
Probe allocates a common FlexCop device with USB-specific private storage, installs bus callbacks, initializes USB interface alternate setting 1, initializes the common FlexCop device, and starts isochronous transfer. Isochronous URB completion scans completed frames, unwraps 190-byte USB media packets that start with `0xff`, validates embedded TS sync byte `0x47`, passes 188-byte TS packets to the common demux, and resubmits the URB.

## Dependencies
The file depends on Linux USB core and shared FlexCop common APIs from `drivers/media/common/b2c2`, including register types, demux packet passing, SRAM setup, WAN speed setup, and common device lifecycle.

## Integration points
The USB backend sets `fc->read_ibi_reg`, `fc->write_ibi_reg`, `fc->i2c_request`, `fc->get_mac_addr`, and `fc->stream_control`. It registers as a USB driver for VID/PID `0x0af7:0x0101`.

## Risks
Isochronous streaming is started during transfer init while `stream_control()` is effectively a stub, so common stream gating may not stop USB traffic. Packet framing uses a temporary buffer to handle partial 190-byte packets; overflow assumptions depend on `tmp_buffer` sizing. Control-message transfers use a shared 80-byte buffer protected by `data_mutex`.

## Test/build signals
Runtime signals include successful USB probe, common FlexCop initialization, isochronous URB submission, TS packet delivery, MAC read from V8 flash memory, and clean disconnect freeing URBs and coherent buffers.
