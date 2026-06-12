# Research: sources/linux/drivers/usb/gadget/function/f_subset.c

## Purpose

`f_subset.c` implements the CDC Subset/SAFE Ethernet gadget function. It provides a simple Ethernet data path over one USB interface with two bulk endpoints and no real CDC control plane, while adding MDLM/SAFE and CDC Ethernet descriptors to help host drivers bind to the otherwise non-standard protocol.

## Important APIs/Data Structures

`struct f_gether` embeds `struct gether port` and stores a CDC-format host Ethernet address string. The descriptor set contains one communication-class MDLM interface with two bulk endpoints, CDC header and MDLM descriptors, a SAFE detail descriptor, and a CDC Ethernet descriptor with dynamic MAC-address string ID. FS, HS, and SS endpoint descriptors are assigned by speed, including SS bulk companion descriptors.

Configfs uses `struct f_gether_opts` and the USB Ethernet configfs macros to expose `dev_addr`, `host_addr`, `qmult`, and `ifname`. The data path is inherited from `u_ether` through `gether_connect()` and `gether_disconnect()`.

## Control Flow

`geth_alloc_inst()` creates the option object, initializes its lock, allocates the default Ethernet netdev, and initializes the configfs group. `geth_alloc()` creates the per-function object, increments the option refcount, obtains the host address string for the CDC Ethernet descriptor, sets `port.ioport` to the netdev private area, initializes the default CDC filter, and installs callbacks.

`geth_bind()` registers or attaches the netdev on first bind, attaches interface/MAC strings, allocates the interface ID, autoconfigures bulk endpoints, mirrors endpoint addresses into HS/SS descriptors, assigns descriptor tables, increments bind count, and retains the attached gadget reference on success. `geth_set_alt()` resets any active link, configures endpoints by speed, and calls `gether_connect()`. `geth_disable()` disconnects the network path, while `geth_unbind()` frees descriptors, resets the first string ID, decrements bind count, and detaches the gadget if needed.

## Dependencies

This file depends on USB composite/gadget APIs, Linux Ethernet helpers, `u_ether.h`, `u_ether_configfs.h`, and `u_gether.h`. The actual network packet movement and netdev management are delegated to the generic Ethernet gadget support.

## Integration Points

The function registers as `geth` through `DECLARE_USB_FUNCTION_INIT()`, while presenting itself as function name `cdc_subset`. It integrates with configfs using shared USB Ethernet attributes, with the kernel network stack through a `gether` netdev, and with host USB networking drivers that understand CDC Subset, Linux ARMLINUX, or MCCI SAFE-style descriptors.

## Risks

The protocol is not a strict standard, so host binding can depend on descriptor interpretation and platform drivers. Static descriptor objects are patched with interface numbers, string IDs, MAC string pointers, and endpoint addresses during bind. Multiple function instances rely on careful option locking and descriptor-copy behavior. Network-device lifecycle is split across bind counts, configfs refs, and gadget attach/detach, so mismatched unbind/free paths can leak or detach too early.

## Test/Build Signals

Build signals include successful compilation with USB Ethernet helpers and configfs macros. Runtime tests should create a `geth` configfs function, verify MAC/qmult/ifname attributes, enumerate descriptors including MDLM/SAFE and CDC Ethernet MAC string, bring up the netdev after set-alt, pass Ethernet traffic in both directions, and exercise disable/unbind with bind counts returning to zero.
