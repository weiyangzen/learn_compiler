# Research: sources/linux/drivers/usb/gadget/function/u_ether.h

## Purpose
This header defines the public contract for the shared Ethernet-over-USB gadget utility. It describes the USB-side `gether` link object, module parameter macro, setup/accessor helpers, and connect/disconnect APIs used by Ethernet-like USB functions.

## Important APIs and Data Structures
`struct gether` embeds `struct usb_function`, points to its active `eth_dev`, owns IN/OUT endpoints, CDC filter state, ZLP policy, optional framing callbacks, fixed-size NCM-style bundle limits, multi-frame capability, open/close hooks, and suspend state. `USB_ETHERNET_MODULE_PARAMETERS()` declares common `qmult`, `dev_addr`, and `host_addr` parameters. The header declares setup, register, attach/detach, MAC, qmult, ifname, cleanup, suspend/resume, connect, and disconnect helpers. `can_support_ecm()` and `gether_bitrate()` provide capability/rate helpers.

## Control Flow
Function drivers allocate or receive a netdev through setup helpers, configure a `gether` instance with endpoints and framing behavior, then call `gether_connect()` when the data interface becomes active and `gether_disconnect()` when it is disabled. Attribute paths call the getter/setter APIs before bind or while protected by option locks.

## Dependencies
The header depends on Linux error, Ethernet, netdevice, USB composite, and USB CDC declarations. Its implementation is in `u_ether.c`.

## Integration Points
ECM, EEM, NCM, RNDIS, subset, and related configfs helpers use this API. The endpoint descriptors and wrapper callbacks are function-specific; queueing, carrier state, MAC handling, and netdev operations are shared.

## Risks
The comments note a limitation of one active link per configuration. `gether` fields must be fully configured before connection, especially endpoint descriptors and fixed-frame lengths. Incorrect packet-filter or ZLP settings can create host interoperability failures.

## Test and Build Signals
Compile all Ethernet gadget functions against this header. Runtime validation includes MAC/qmult/ifname configfs attributes, successful link activation at full/high/super speed, correct bitrate reporting, and clean disconnect after endpoint disable.
