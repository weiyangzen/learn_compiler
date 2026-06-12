# Research: sources/linux/drivers/usb/gadget/function/u_ecm.h

## Purpose
This header defines the configfs/function-instance option state for the CDC Ethernet Control Model gadget function.

## Important APIs and Data Structures
`struct f_ecm_opts` embeds `struct usb_function_instance`, carries the associated `struct net_device`, tracks whether the netdev was already bound by a legacy composite driver, counts active binds, and protects mutable configfs state with `lock` and `refcnt`.

## Control Flow
ECM instance allocation initializes this option object. Configfs attributes and symlink creation/removal take `lock`, while function bind/unbind paths use `bound` and `bind_count` to decide whether the shared netdev needs registration or has already been registered elsewhere.

## Dependencies
The file depends on USB composite declarations and externally on the shared Ethernet utility APIs used by the ECM implementation.

## Integration Points
The ECM function implementation consumes this struct when creating a `gether` link backed by `u_ether.c`. Legacy gadgets can pre-register and share the netdev, while configfs-composed gadgets typically let the ECM function own registration.

## Risks
Incorrect `bind_count` or `bound` handling can double-register or prematurely unregister the netdev. Configfs writes must honor `refcnt` to prevent changing link identity while a function instance is active.

## Test and Build Signals
Build coverage comes from compiling the ECM function. Runtime signals include configfs ECM instance creation, successful netdev registration exactly once across binds, stable MAC/qmult attributes, and clean unbind without stale references.
