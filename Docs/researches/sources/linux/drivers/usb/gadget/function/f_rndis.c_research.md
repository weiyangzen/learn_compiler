# Research: sources/linux/drivers/usb/gadget/function/f_rndis.c

## Purpose

`f_rndis.c` implements a Microsoft RNDIS Ethernet-over-USB gadget function. It wraps the generic `gether` Ethernet transport with RNDIS packet framing, CDC ACM-like control descriptors, a CDC encapsulated-command control protocol, and an interrupt notification endpoint for `RESPONSE_AVAILABLE` signaling.

## Important APIs/Data Structures

`struct f_rndis` embeds `struct gether port` and adds control/data interface IDs, the host Ethernet address, optional vendor/manufacturer parameters, a `struct rndis_params` protocol engine, a notification endpoint/request, and an atomic notification counter.

Descriptor tables include an interface association descriptor, a control interface that looks like CDC ACM, CDC header/call-management/ACM/union descriptors, an interrupt status endpoint, and a CDC data interface with bulk IN/OUT endpoints. Full-speed, high-speed, and super-speed descriptors are patched with autoconfigured endpoint addresses.

The data path uses `rndis_add_header()` to prepend RNDIS packet headers and `rndis_rm_hdr` from the RNDIS support layer to unwrap received packets. Configfs uses `f_rndis_opts` with inherited USB Ethernet attributes plus writable class/subclass/protocol values and optional Microsoft OS descriptor support.

## Control Flow

`rndis_alloc_inst()` creates the shared Ethernet netdev, initializes configfs and OS descriptor state, and records default IAD class fields. `rndis_alloc()` creates the per-function object, copies host/vendor metadata from options, installs RNDIS wrap/unwrap handlers, registers a RNDIS protocol instance with `rndis_register()`, and assigns composite callbacks.

`rndis_bind()` optionally allocates an OS descriptor table, registers or attaches the backing netdev, attaches strings, allocates control/data interface IDs, autoconfigures bulk and notify endpoints, allocates the notify request, assigns speed descriptors, sets RNDIS medium/host MAC/vendor parameters, and increments bind count.

`rndis_setup()` handles CDC `SEND_ENCAPSULATED_COMMAND` by accepting the control OUT data and parsing it in `rndis_command_complete()`. It handles `GET_ENCAPSULATED_RESPONSE` by copying the next queued RNDIS response into ep0. When the RNDIS engine has a response, `rndis_response_available()` queues an interrupt notification and coalesces multiple pending notifications with `notify_count`; `rndis_response_complete()` drains or resets that counter.

`rndis_set_alt()` enables the notification endpoint for the control interface and configures/connects the `gether` data port for the data interface. It deliberately activates the data endpoints before RNDIS packet filters are nonzero, with `cdc_filter` initially zero. `rndis_open()` and `rndis_close()` signal link medium state to the RNDIS engine, and `rndis_disable()` uninitializes RNDIS, disconnects Ethernet, and disables notify.

## Dependencies

This file depends on `u_ether.h`/`u_ether_configfs.h` for netdev-backed USB Ethernet transport, `u_rndis.h` and `rndis.h` for protocol state and OID handling, USB composite/gadget APIs, configfs helpers, Linux Ethernet helpers, and optional Microsoft OS descriptor plumbing.

## Integration Points

The function registers as `rndis` through `DECLARE_USB_FUNCTION_INIT()`. It integrates with the generic USB Ethernet stack via `gether_connect()`, `gether_disconnect()`, `gether_setup_default()`, and Ethernet configfs macros. `rndis_borrow_net()` is exported so another function instance can supply an existing netdev. At USB level it integrates via CDC class control requests, a status interrupt endpoint, IAD descriptors, and optional OS descriptors.

## Risks

RNDIS has host interoperability risk by design: the source comments call out ambiguous specs and Windows-specific behavior. The code uses static descriptors patched at bind time, so descriptor copying and bind sequencing are important. Notification coalescing depends on `notify_count` staying synchronized with endpoint queue/completion outcomes. The data link is connected before RNDIS is fully data-initialized, so packet filtering and host command order affect visible behavior. Borrowed netdev ownership changes free/unbind behavior and must be paired correctly.

## Test/Build Signals

Build signals include resolving `rndis_*` protocol helpers, USB Ethernet helpers, and configfs macros. Runtime checks should verify configfs attributes for MACs, qmult, ifname, and class/subclass/protocol; enumeration with IAD/control/data/notify descriptors; Windows-compatible OS descriptor exposure when enabled; successful encapsulated command/response exchange; notification endpoint traffic; RNDIS initialization through packet-filter OIDs; and clean disconnect/unbind with notify request memory freed.
