# Research: sources/linux/drivers/scsi/scsi_dh.c

## Purpose

`scsi_dh.c` implements the SCSI device handler registry and attachment layer. Device handlers encapsulate target-specific path management or asymmetric access behavior, such as ALUA, EMC, HP switched paths, or RDAC arrays. The file decides which handler to use, attaches and detaches handlers from `struct scsi_device`, and exposes request-queue based APIs for multipath and transport users.

## Important APIs and Data Structures

- `scsi_dh_list` is the global list of registered `struct scsi_device_handler` instances.
- `list_lock` protects registration list operations and lookups.
- `struct scsi_dh_blist` and `scsi_dh_blist[]` map vendor/model prefixes to handler names.
- `scsi_register_device_handler()` and `scsi_unregister_device_handler()` are exported registration APIs for handler modules.
- `scsi_dh_add_device()` auto-attaches a handler during device setup if ALUA or the built-in vendor/model table selects one.
- `scsi_dh_release_device()` detaches a handler during device teardown.
- `scsi_dh_activate()`, `scsi_dh_set_params()`, `scsi_dh_attach()`, and `scsi_dh_attached_handler_name()` are exported request-queue based management APIs.

The central external data object is `struct scsi_device_handler`, which supplies `name`, `module`, `attach`, `detach`, and optional `activate`, `set_params`, `prep_fn`, and `check_sense` style callbacks.

## Control Flow

Automatic selection begins in `scsi_dh_find_driver()`. Devices with target port group support select `alua`; otherwise the static blacklist-style table is scanned for vendor/model prefixes and returns a handler name such as `emc`, `hp_sw`, or `rdac`.

`scsi_dh_add_device()` finds the handler name, looks up an already registered handler without autoloading, and attempts attachment. Attachment takes a module reference with `try_module_get()`, invokes the handler's `attach()` callback, maps handler-specific status values to Linux errors on failure, logs non-unsupported failures, releases the module on failure, and stores `sdev->handler` on success.

Manual attachment through `scsi_dh_attach()` obtains the `struct scsi_device` from a request queue, autoloads `scsi_dh_<name>` if needed, rejects conflicting already-attached handlers, and then uses the same attachment helper.

Activation and parameter changes also start from a request queue. They acquire an `sdev` reference through `scsi_device_from_queue()`, check handler presence and device state, call the optional handler callback when available, invoke completion callbacks immediately for no-handler or offline cases, and drop the device reference.

Registration checks for duplicate names and required `attach`/`detach` callbacks before linking the handler into `scsi_dh_list`. Unregistration verifies presence and removes the list node.

## Dependencies

This file depends on the SCSI device-handler public interface in `scsi_dh.h`, request-queue to SCSI-device translation from `scsi_lib.c`, module reference counting, list management, spinlocks, and SCSI device states such as `SDEV_CANCEL`, `SDEV_DEL`, and `SDEV_OFFLINE`.

It also relies on the scan path calling `scsi_dh_add_device()` and the teardown path calling `scsi_dh_release_device()`.

## Integration Points

- Device handler modules register themselves with `scsi_register_device_handler()`.
- Multipath users call `scsi_dh_activate()` and `scsi_dh_set_params()` against request queues.
- `scsi_lib.c` consults attached handlers during command preparation through `sdev->handler->prep_fn`.
- `scsi_error.c` consults attached handlers for sense interpretation through `sdev->handler->check_sense`.
- Scan and teardown code attach and detach handlers for each `struct scsi_device`.

## Risks

- `__scsi_dh_lookup()` uses prefix matching with `strncmp(tmp->name, name, strlen(tmp->name))`; ambiguous handler names could match unexpectedly.
- Automatic device attachment only checks already registered handlers and does not request modules, so handler load ordering affects auto-attach behavior.
- `scsi_dh_handler_detach()` assumes `sdev->handler` is valid and does not clear it in this file; teardown ordering must prevent later use.
- Activation callbacks may be invoked from the caller's context, and the API comment warns callers not to hold locks needed by the completion callback.
- Registration and unregistration only protect the global list, not all possible concurrent uses of a handler already attached to devices; module references during attach mitigate unload while attached.

## Test/Build Signals

- Build coverage needs at least one device-handler module using the exported registration APIs.
- Registration tests should cover duplicate names, missing mandatory callbacks, successful register/unregister, and lookup with autoload.
- Runtime tests should verify ALUA auto-selection, vendor/model table selection, manual attach conflicts, parameter passing, activation callbacks for online/offline/no-handler cases, and module reference release on detach.
