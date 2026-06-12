# Research: sources/linux/drivers/usb/gadget/function/u_rndis.h

## Purpose
This header defines option state and a netdev-sharing helper for the USB RNDIS gadget function.

## Important APIs and Data Structures
`struct f_rndis_opts` embeds a USB function instance and stores vendor ID, manufacturer string, associated `net_device`, bind count, whether the netdev is borrowed from a legacy composite driver, RNDIS configfs interface group, Microsoft OS descriptor, extended compatible ID, class/subclass/protocol bytes, mutex, and refcount. `rndis_borrow_net()` marks an instance as using an externally owned netdev.

## Control Flow
RNDIS instance allocation initializes these options. Configfs updates identity, OS descriptor, and USB class fields while locked. Bind/unbind use `bind_count` and `borrowed_net` to determine netdev registration ownership. `rndis_borrow_net()` is used by legacy compositions that share a pre-created network device.

## Dependencies
The header depends on USB composite declarations and external netdevice/configfs/OS descriptor definitions used by the implementation.

## Integration Points
`f_rndis.c` combines this option state with `u_ether.c` for packet transport and RNDIS control-message handling for host negotiation. OS descriptor fields support Windows host matching.

## Risks
Borrowed netdev lifetime must outlive the RNDIS instance using it. Bind count and borrowed ownership mistakes can double-register or free the wrong netdev. Manufacturer and OS descriptor strings must remain stable while bound.

## Test and Build Signals
Build signal is RNDIS function compilation. Runtime validation includes configfs RNDIS creation, Windows-compatible OS descriptor enumeration, RNDIS initialization/control exchange, network traffic through the shared netdev, and clean unbind with borrowed and owned netdev cases.
