# Research: sources/linux/net/nfc/netlink.c

## Purpose
This file implements the NFC generic netlink control and event interface. It exposes commands for device enumeration, power, polling, target activation, DEP link control, LLCP parameters and service discovery, firmware download, secure elements, vendor commands, and asynchronous multicast notifications.

## Important APIs and Data Structures
- `nfc_genl_family` is the generic netlink family with `NFC_GENL_NAME`, `NFC_GENL_VERSION`, policies, multicast group, and `nfc_genl_ops`.
- `nfc_genl_policy[]` and `nfc_sdp_genl_policy[]` validate top-level NFC attributes and nested LLCP SDP attributes.
- Command handlers include `nfc_genl_get_device()`, `nfc_genl_dev_up()`, `nfc_genl_start_poll()`, `nfc_genl_activate_target()`, `nfc_genl_llc_get_params()`, `nfc_genl_fw_download()`, `nfc_genl_se_io()`, and `nfc_genl_vendor_cmd()`.
- Event functions exported to the NFC core include `nfc_genl_targets_found()`, `nfc_genl_device_added()`, `nfc_genl_dep_link_up_event()`, secure-element events, and firmware-download completion.
- Per-device `struct nfc_genl_data` stores `poll_req_portid` and a mutex used to authorize stop-poll against the opener netlink port.

## Control Flow
Dump operations resolve an NFC device from `NFC_ATTR_DEVICE_INDEX` or iterate `nfc_class` under `nfc_devlist_mutex`, then serialize devices, targets, or secure elements into multi-part generic netlink replies. Command handlers validate required attributes, get the target `struct nfc_dev`, invoke NFC core operations such as `nfc_dev_up()`, `nfc_start_poll()`, or `nfc_enable_se()`, and release device references.

Polling records the requesting netlink port id so only the same port can stop it. A netlink notifier watches `NETLINK_URELEASE`; when a userspace port disappears, deferred work scans devices and stops polling for abandoned requests. Event helpers allocate multicast messages and publish state changes to the NFC multicast group.

Vendor commands find a matching `struct nfc_vendor_cmd` by vendor id and subcommand, set `dev->cur_cmd_info` while executing the callback, and support replies through `__nfc_alloc_vendor_cmd_reply_skb()` plus `nfc_vendor_cmd_reply()`.

## Dependencies
The file depends on generic netlink, NFC core structures from local `nfc.h`, LLCP helpers from `llcp.h`, NFC UAPI constants, device iteration, and secure-element callbacks. It also relies on device locking, `nfc_get_device()`/`nfc_put_device()`, and LLCP local reference management.

## Integration Points
This is the userspace control plane for the NFC subsystem. NFC core code calls its event helpers when devices, targets, DEP links, LLCP service discovery results, secure elements, or firmware downloads change. Userspace tools communicate through the NFC generic netlink family, while vendor driver callbacks can return custom replies through the exported vendor-reply helpers.

## Risks
Many handlers run under device locks or per-device genl mutexes; lock ordering with NFC core operations must remain consistent. Multipart dumps retain device references across callbacks and must release them in `done` handlers. The notifier path stops polling asynchronously after userspace exit, so races around `poll_req_portid` are guarded by `genl_data_mutex`. Secure-element transaction and IO paths take ownership of callback contexts and event buffers, making error-path frees important. Most operations use deprecated non-strict validation flags, so handlers must continue validating required attributes defensively.

## Test and Build Signals
Build signals include generic netlink registration success in `nfc_genl_init()` and exported symbols resolving against NFC core users. Runtime tests should exercise device/target/SE dumps, privileged command permissions, start/stop polling ownership, netlink port release cleanup, LLCP parameter validation, firmware download notification, secure-element APDU callbacks, and vendor command reply paths.
