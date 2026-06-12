# Research: sources/linux/include/linux/hdlc.h

## Purpose
This header defines generic HDLC network-device support interfaces for protocol modules and hardware drivers.

## Important APIs/Data Structures
`struct hdlc_proto` defines protocol callbacks for open, close, carrier start/stop, detach, ioctl, type translation, receive, transmit, module ownership, and protocol list linkage. `hdlc_device` is stored in `netdev_priv()` and contains hardware attach/xmit callbacks plus HDLC internal protocol, carrier/open state, lock, state, and private driver data.

## Control Flow
Hardware drivers allocate/register an HDLC netdev, call `hdlc_open()` and `hdlc_close()` from netdev operations, point start transmit at `hdlc_start_xmit()`, and use `hdlc_ioctl()` for user protocol selection. Protocols register with `register_hdlc_protocol()` and can be attached/detached to a device.

## Dependencies
The header depends on skbuffs, net devices, HDLC ioctl definitions, UAPI HDLC types, spinlocks, modules, and Ethernet protocol constants.

## Integration Points
It bridges hardware WAN/HDLC drivers with protocol implementations such as raw HDLC or PPP-like modes. `hdlc_type_trans()` sets `skb->dev`, resets the MAC header, and delegates protocol-specific type translation when available.

## Risks
Hardware and protocol callbacks share ownership of transmit and receive paths; attach/detach must be serialized with open/close state. `debug_frame()` prints up to 100 bytes and should not be used on hot paths except for diagnostics.

## Test/Build Signals
Build signals include HDLC core, protocol modules, and hardware drivers. Runtime signals include protocol attach via ioctl, carrier-driven start/stop callbacks, transmit delegation, receive type translation, and clean unregister.
