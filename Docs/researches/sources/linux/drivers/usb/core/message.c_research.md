# Research: sources/linux/drivers/usb/core/message.c

## Purpose
`message.c` implements usbcore's synchronous message helpers and the configuration/interface state transitions built on top of control URBs. It provides exported APIs for control, bulk, interrupt, scatter-gather, descriptor, string, status, halt-clear, interface-altsetting, device-configuration, wireless-status, asynchronous driver-requested configuration changes, and CDC functional descriptor parsing.

## Important APIs/Data Structures
- `struct api_context` couples a completion with the final URB status for blocking request helpers.
- `usb_control_msg()`, `usb_control_msg_send()`, and `usb_control_msg_recv()` allocate/setup control requests and wait for completion.
- `usb_bulk_msg()`, `usb_bulk_msg_killable()`, and `usb_interrupt_msg()` wrap synchronous non-control transfers.
- `struct usb_sg_request`, `usb_sg_init()`, `usb_sg_wait()`, and `usb_sg_cancel()` coordinate scatter-gather bulk/interrupt transfers over one or many URBs.
- Descriptor helpers include `usb_get_descriptor()`, `usb_string()`, `usb_cache_string()`, `usb_get_device_descriptor()`, `usb_set_isoch_delay()`, and `usb_get_status()`.
- Endpoint/interface/configuration helpers include `usb_clear_halt()`, `usb_disable_endpoint()`, `usb_reset_endpoint()`, `usb_disable_interface()`, `usb_disable_device()`, `usb_enable_endpoint()`, `usb_enable_interface()`, `usb_set_interface()`, `usb_reset_configuration()`, and `usb_set_configuration()`.
- `usb_if_device_type` defines USB interface release and uevent behavior; `find_iad()` associates interfaces with IAD descriptors.
- `struct set_config_request` and `usb_driver_set_configuration()` provide deferred configuration changes from interface drivers.
- `cdc_parse_cdc_header()` parses class-specific CDC descriptors into `struct usb_cdc_parsed_header`.

## Control Flow
Synchronous transfer helpers allocate or receive a URB, fill it, submit via `usb_submit_urb()`, and wait in `usb_start_wait_urb()`. Timeout or signal paths kill the URB, report final length, and always free the temporary URB.

Scatter-gather setup chooses either host-controller SG support or one URB per SG entry. `usb_sg_wait()` submits URBs until complete or failed; `sg_complete()` accumulates bytes, records the first hard error, unlinks pending URBs after faults, and completes the request when the outstanding count reaches zero.

Configuration flow is centered on `usb_set_configuration()`: resolve the target config, preallocate interfaces, autoresume, tear down old interfaces with `usb_disable_device()`, cancel pending async config work, reserve HCD bandwidth with LPM disabled, initialize new interface devices/endpoints, send `SET_CONFIGURATION`, install `actconfig`, enable LPM/LTM, then `device_add()` interfaces so drivers can bind. `usb_set_interface()` follows a smaller altsetting version of the same pattern: disable current endpoints, reserve bandwidth, send or emulate `SET_INTERFACE`, switch `cur_altsetting`, recreate sysfs endpoint files, and enable new endpoints.

## Dependencies
- USB public/core headers: `linux/usb.h`, `linux/usb/hcd.h`, `linux/usb/cdc.h`, `linux/usb/quirks.h`, `linux/usb/of.h`, and internal `"usb.h"`.
- Kernel subsystems: completions, workqueues, device model, runtime PM, ACPI companion assignment, OF node lookup, scatterlists, memory allocation, NLS/UTF-16 conversion.
- HCD callbacks and helpers: `usb_hcd_alloc_bandwidth()`, `usb_hcd_flush_endpoint()`, `usb_hcd_disable_endpoint()`, `usb_hcd_reset_endpoint()`, LPM/LTM helpers, and endpoint sysfs helpers.

## Integration Points
- Used by USB class drivers for simple synchronous control and bulk I/O.
- Enumeration and reconfiguration paths call into descriptor, string, endpoint, interface, and configuration helpers.
- Sysfs configuration writes in `sysfs.c` call `usb_set_configuration()`, and interface sysfs files are recreated here when altsettings change.
- Device-tree and ACPI integration happens when new interface devices receive OF nodes and ACPI companions.
- CDC network/serial class drivers use `cdc_parse_cdc_header()`.

## Risks
- These helpers sleep and must not be called from interrupt context unless explicitly asynchronous alternatives are used.
- Configuration and altsetting changes destroy interface devices, unbind drivers, disable endpoints, and can leave a device partially usable if a late control request fails.
- Bandwidth and LPM transitions are guarded by `hcd->bandwidth_mutex`; wrong lock ordering can deadlock with driver-model removal paths.
- Scatter-gather cancellation depends on careful count/status updates under `io->lock`; misuse after cleanup can touch freed URBs.
- String descriptor handling contains device-workaround logic and language-id caching; malformed devices can return partial or non-UTF-16 data.
- Deferred `usb_driver_set_configuration()` has no completion result for callers and only marks pending requests cancelled.

## Test/Build Signals
- Built when usbcore is built; depends on the core USB stack, HCD internals, OF support where configured, and CDC descriptor definitions.
- Useful validation includes USB enumeration, `SET_CONFIGURATION`/`SET_INTERFACE`, control transfer error handling, SG bulk I/O, string descriptor reads, sysfs config changes, and CDC descriptor parser users.
- Lockdep and runtime-PM testing are important around configuration changes, interface unregistration, and asynchronous set-configuration work.
