# Research: sources/linux/include/linux/rpmsg.h

## Purpose
This header defines the public remote-processor messaging bus interface. It models rpmsg devices, endpoints, channel metadata, driver registration, send/receive APIs, flow control, and byte-order conversion wrappers.

## Important APIs/Data Structures
Core structures are `struct rpmsg_channel_info`, `struct rpmsg_device`, `struct rpmsg_endpoint`, and `struct rpmsg_driver`. Receive and flow callbacks are `rpmsg_rx_cb_t` and `rpmsg_flowcontrol_cb_t`. Public APIs include `rpmsg_register_device[_override]()`, `rpmsg_unregister_device()`, `__register_rpmsg_driver()`, `unregister_rpmsg_driver()`, `rpmsg_create_ept()`, `rpmsg_destroy_ept()`, `rpmsg_send()`, `rpmsg_sendto()`, `rpmsg_trysend()`, `rpmsg_trysendto()`, `rpmsg_poll()`, `rpmsg_get_mtu()`, and `rpmsg_set_flow_control()`.

## Control Flow
Transports create `rpmsg_device` instances with source/destination addresses and optional announcement behavior. Drivers register `struct rpmsg_driver` tables; the bus probes matching devices and binds the channel endpoint to callbacks. Inbound transport messages resolve to an endpoint address and invoke its callback under endpoint callback locking. Outbound paths send through an endpoint, optionally targeting an explicit destination.

## Dependencies
The header depends on the device model, module/device id tables, krefs, mutexes, polling types, `uapi/linux/rpmsg.h`, and `linux/rpmsg/byteorder.h`. All operational APIs are conditional on `CONFIG_RPMSG`; disabled builds return `-ENXIO`, `NULL`, or no-op behavior.

## Integration Points
Rpmsg transports and remoteproc drivers use this bus interface to expose remote services. Client drivers use `register_rpmsg_driver()` or `module_rpmsg_driver()` to bind service names and exchange packets. Byte-order helpers bridge transport-native rpmsg typed values with CPU values.

## Risks
Endpoint lifetime is refcounted and callback mutation is protected by `cb_lock`; drivers must not hold stale endpoint pointers after destroy. Disabled-config stubs intentionally warn in several paths. The local source snapshot contains a duplicated `rpmsg_sendto()` declaration line in the disabled `CONFIG_RPMSG` branch, which is a build hygiene risk to verify.

## Test/Build Signals
Build with and without `CONFIG_RPMSG` to exercise real prototypes and stubs. Runtime signals include driver probe/remove, endpoint creation/destruction, blocking and try-send behavior, poll readiness, MTU reporting, and flow-control callback delivery.
