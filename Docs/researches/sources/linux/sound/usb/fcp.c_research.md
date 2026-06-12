# Research: sources/linux/sound/usb/fcp.c

## Purpose
`fcp.c` implements the Focusrite Control Protocol bridge for supported Focusrite USB audio devices. It exposes a privileged ALSA hwdep interface for user-space protocol drivers and implements a kernel-side volatile Level Meter control.

## Important APIs/data structures
The public entry point is `snd_fcp_init()`. Internal `struct fcp_data` stores mixer linkage, command synchronization, notification state, Focusrite interface/endpoint properties, initialization opcodes, sequence numbers, meter maps, meter buffers, and label TLV data. `struct fcp_usb_packet` models command headers. IOCTL handlers support protocol version, init, generic commands, meter map, and meter labels.

## Control flow
Initialization allocates private data, locates the vendor-specific interface, and registers an exclusive hwdep. User space opens with `CAP_SYS_RAWIO`, initializes protocol via step0 and two FCP commands, then sends commands. `fcp_usb()` transmits a request, waits for an interrupt URB ACK, reads the response, and validates size, sequence, opcode, and error. The notify URB also wakes readers for device events. Meter reads reinitialize if needed, request current levels, map slots to ALSA channels, and return integer values.

## Dependencies
It depends on USB mixer infrastructure, ALSA hwdep/control/TLV APIs, UAPI `sound/fcp.h`, `helper.c` control-message wrapper, and USB interrupt URBs.

## Integration points
`snd_fcp_init()` is called from USB mixer/device setup for compatible Focusrite paths. User space such as `fcp-server` drives most protocol behavior through hwdep.

## Risks
This is security sensitive because it accepts user-supplied commands; it requires `CAP_SYS_RAWIO` and blocks flash erase/write to App_Gold. Races around suspend/reinit, notification URB lifetime, label TLV mutation, and command timeouts need care.

## Test/build signals
Build requires current FCP UAPI definitions. Runtime signals include hwdep creation, "Focusrite Control Protocol Driver ready", FCP request/response mismatch logs, timeout logs, and meter control visibility.
