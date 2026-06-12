# Research: sources/linux/drivers/usb/gadget/function/u_gether.h

## Purpose
This header defines option state for the CDC subset Ethernet gadget function.

## Important APIs and Data Structures
`struct f_gether_opts` embeds `struct usb_function_instance`, stores the associated `net_device`, records legacy pre-binding state with `bound`, counts active binds with `bind_count`, and uses `lock`/`refcnt` for configfs lifetime and mutation control.

## Control Flow
The subset function initializes this option object during instance allocation. Configfs accesses option fields under `lock`, and bind/unbind paths use `bound` plus `bind_count` to coordinate whether the shared netdev should be registered or is already owned elsewhere.

## Dependencies
The header includes USB composite declarations. Its netdev is supplied and managed through the shared Ethernet gadget utility layer.

## Integration Points
The subset function implementation consumes this object while building a `gether` link over `u_ether.c`. It follows the same option pattern as ECM and EEM for shared netdev handling.

## Risks
Incorrect bind accounting can double-register or leak a netdev. Configfs mutations must be blocked while referenced to avoid changing link identity during active USB configurations.

## Test and Build Signals
Build signal is successful subset-function compilation. Runtime signals include configfs instance creation, one netdev registration across binds, correct MAC/qmult attributes through shared Ethernet helpers, and clean unbind/free behavior.
