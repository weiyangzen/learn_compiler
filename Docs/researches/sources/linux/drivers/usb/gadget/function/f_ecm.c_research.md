# Research: sources/linux/drivers/usb/gadget/function/f_ecm.c

## Purpose
`f_ecm.c` implements the USB CDC Ethernet Control Model function. It exposes an Ethernet-over-USB network link using a CDC control interface, a data interface with alternate settings, bulk data endpoints, and an interrupt notification endpoint for link and speed changes.

## Important APIs and Data Structures
- `struct f_ecm` embeds `struct gether`, stores control/data interface IDs, CDC-format host MAC string, notification endpoint/request, notification state/count, and open/closed state.
- `enum ecm_notify_state` sequences no notification, network connection notification, then speed-change notification.
- Descriptor tables define IAD, CDC control descriptors, CDC Ethernet descriptor, data altsetting 0 with no endpoints, data altsetting 1 with two bulk endpoints, full/high/super-speed endpoint descriptors, and SuperSpeed companion descriptors.
- `ecm_setup()` handles `USB_CDC_SET_ETHERNET_PACKET_FILTER`.
- `ecm_set_alt()` activates control endpoint at alt 0 and data endpoints only when the data interface selects altsetting 1.
- `ecm_get_alt()`, `ecm_disable()`, `ecm_open()`, `ecm_close()`, `ecm_suspend()`, `ecm_resume()`, and `ecm_get_status()` provide composite and gether lifecycle behavior.
- Configfs options use `struct f_ecm_opts` and Ethernet configfs macros for `dev_addr`, `host_addr`, `qmult`, and `ifname`.

## Control Flow
- `ecm_alloc_inst()` creates an options object, initializes its mutex and configfs group, and creates a default gether netdev.
- `ecm_alloc()` creates a function instance, increments option refcount, copies the host MAC address in CDC string form, attaches `gether` private data, and wires composite callbacks.
- `ecm_bind()` verifies the gadget can support ECM, registers or attaches the netdev for the gadget, attaches strings, allocates control and data interface IDs, autoconfigures IN/OUT/NOTIFY endpoints, allocates the notification request, mirrors endpoint addresses into HS/SS descriptors, assigns descriptors, and increments bind count.
- Host class request `SET_ETHERNET_PACKET_FILTER` updates `port.cdc_filter` through `ecm_setup()`.
- SET_INTERFACE drives `ecm_set_alt()`: data alt 0 disconnects/inactive, data alt 1 configures endpoints, sets ZLP/filter policy, connects the gether netdev, and schedules connect/speed notifications.
- Notification completion decrements/reset the atomic in-flight count and advances to the next notification state.
- Unbind dequeues in-flight notify requests, frees descriptors and request buffers, decrements bind count, and detaches the gadget when no bound users remain.

## Dependencies
- Uses USB gadget/composite APIs, CDC constants, Linux Ethernet helpers, `u_ether.h`, `u_ether_configfs.h`, and `u_ecm.h`.
- Depends on gether for netdev setup/registration, packet I/O, suspend/resume, bitrate reporting, attach/detach, and MAC address formatting.
- Depends on composite helpers for strings, interface IDs, endpoint autoconfiguration, speed-specific endpoint setup, descriptor assignment, and function remote-wakeup status.

## Integration Points
- Available as configfs function name `ecm.INSTANCE` and composite function name `"cdc_ethernet"`.
- Hosts see a CDC ECM function with one communication interface and one data interface requiring alternate setting 1 for data traffic.
- Integrates with the Linux network stack through the gether netdev and with configfs for per-instance MAC/interface parameters.
- Composite SuperSpeed function status calls `ecm_get_status()` to advertise function remote wake capability.

## Risks
- ECM requires a notification endpoint here even though the spec allows it to be optional; devices without a suitable interrupt endpoint fail bind.
- `is_open` has a FIXME for irq-ish locking, so notification state around netdev open/close is concurrency-sensitive.
- ECM is not broadly supported by Microsoft hosts; this is interoperability rather than code correctness risk.
- Alternate-setting behavior must be exact: data must flow only in altsetting 1.
- Notification queuing can be delayed if the host is not polling the interrupt endpoint.

## Test/Build Signals
- Build with `CONFIG_USB_F_ECM` and `CONFIG_USB_U_ETHER`.
- Runtime tests should bind `ecm.*`, verify CDC descriptors including data altsettings, bring up the host network interface, exchange IP traffic, change packet filters, open/close the gadget netdev, and inspect connect/speed notifications.
- Exercise SET_INTERFACE alt 0/1 transitions, suspend/resume, remote-wakeup status, unbind with an in-flight notification, and bind rejection on gadgets failing `can_support_ecm()`.
