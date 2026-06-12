# Research: sources/linux/drivers/s390/crypto/zcrypt_api.c

## Purpose

This file implements the main s390 zcrypt userspace and in-kernel API. It registers `/dev/z90crypt`, supports additional zcrypt character device nodes with per-node permissions, dispatches RSA, CCA CPRB, EP11 CPRB, status, queue-depth, and request-count ioctls, exports in-kernel CPRB send helpers, registers an hwrng provider, and initializes the CCA/EP11 helper subsystems and message-type handlers.

## Important APIs/Data Structures

Global state includes `zcrypt_card_list`, `zcrypt_list_lock`, `zcrypt_ops_list`, `zcrypt_open_count`, the zcrypt debug area, the misc device, and the multi-node cdev/class state. `struct zcdn_device` embeds a `struct device` and `struct ap_perms` to provide per-node ioctl, adapter, usage-domain, and control-domain masks.

Important exported APIs include `zcrypt_msgtype_register()`, `zcrypt_msgtype_unregister()`, `zcrypt_msgtype()`, `zcrypt_send_cprb()`, `zcrypt_send_ep11_cprb()`, `zcrypt_device_status_mask_ext()`, `zcrypt_device_status_ext()`, `zcrypt_rng_device_add()`, `zcrypt_rng_device_remove()`, and `zcrypt_wait_api_operational()`.

## Control Flow

Open selects either global AP permissions or a zcdn node's permissions and stores them in `file->private_data`. Ioctl handling first checks the ioctl permission bit, then dispatches to RSA, CCA, EP11, status, or legacy status handlers. RSA and CPRB send paths build an AP message, scan registered zcrypt cards and queues under `zcrypt_list_lock`, filter by online/config/checkstop state, capabilities, permissions, target card/domain, message size, and queue usability, then choose the least-loaded queue using speed weights and retry penalties. Requests drop references and module ownership after the queue operation.

CCA and EP11 send wrappers retry `-EAGAIN` up to `TRACK_AGAIN_MAX` and trigger one AP bus rescan after `-ENODEV`. RNG reads fetch 4096-byte chunks through CCA RNG requests and expose them via the hwrng framework. Initialization sets up debug, zcdn class/cdev, CCA and EP11 helpers, misc device, and message types.

## Dependencies

This file depends on Linux misc/cdev/class/device, user-copy, hwrng, debugfs/s390 debug, tracepoints, AP bus scanning and permissions, zcrypt card/queue structures from `zcrypt_api.h`, and helper interfaces from `zcrypt_ccamisc.h`, `zcrypt_ep11misc.h`, `zcrypt_msgtype6.h`, and `zcrypt_msgtype50.h`.

## Integration Points

Pkey EP11 code uses `zcrypt_wait_api_operational()` and zcrypt CPRB transport indirectly through EP11 helpers. zcrypt card and queue drivers register hardware objects into `zcrypt_card_list`. Userspace enters through `/dev/z90crypt` or dynamically created zcdn nodes and through class sysfs `create`/`destroy` plus mask attributes.

## Risks

Queue selection combines locking, module refs, device refs, AP permissions, and load accounting; leaks or imbalance would affect hotplug and module unload. User-pointer handling differs for userspace and in-kernel CPRB calls, making `ZCRYPT_XFLAG_USERSPACE` important. Retry and rescan behavior can hide transient AP binding races. Multi-node permissions rely on correct `ap_attr_mutex` usage. Initialization and exit order must keep helper subsystems available while device entry points exist.

## Test/Build Signals

Build requires zcrypt, AP bus, CCA/EP11 helper, hwrng, and tracepoint support. Runtime tests should cover zcdn create/destroy and mask attributes, ioctl permission denial, RSA and CPRB dispatch with no device and with matching devices, EP11 target filtering, status ioctls, legacy status ioctls, RNG registration/refcounting, AP bus rescan retry on `-ENODEV`, and `zcrypt_wait_api_operational()` timeout and success behavior.
