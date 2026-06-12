# Research: sources/linux/drivers/usb/gadget/function/u_phonet.h

## Purpose
This header declares the option state and netdev helper interface for the USB Phonet gadget function.

## Important APIs and Data Structures
`struct f_phonet_opts` embeds `struct usb_function_instance`, records whether the function is bound, and stores its `net_device`. The declared helpers are `gphonet_setup_default()`, `gphonet_set_gadget()`, `gphonet_register_netdev()`, and `gphonet_cleanup()`.

## Control Flow
The Phonet function creates or receives a default netdev, associates it with a USB gadget, registers it, binds the USB function, and later cleans up the netdev when the function instance is removed.

## Dependencies
The header depends on USB composite and USB CDC declarations. Netdevice behavior is implemented by the Phonet function support code rather than the generic Ethernet helper.

## Integration Points
`f_phonet.c` consumes this contract to bridge USB CDC-like descriptors with a Linux Phonet network interface. The option object provides the persistent function-instance state used by configfs or legacy composition.

## Risks
The option struct has no lock/refcount fields unlike many configfs option headers, so lifetime protection must be supplied by the implementation's surrounding function-instance logic. Bound state and netdev registration must remain synchronized to avoid stale interfaces.

## Test and Build Signals
Build signal is Phonet gadget compilation. Runtime validation includes netdev creation/registration, gadget association, host-side Phonet enumeration, data transfer through the netdev, and cleanup without leaked network devices.
