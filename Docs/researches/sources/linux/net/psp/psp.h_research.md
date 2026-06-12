# Research: sources/linux/net/psp/psp.h

## Purpose

`psp.h` is the internal PSP subsystem header. It shares device registry state, reference helpers, and cross-file function prototypes among PSP core, netlink, and socket association code.

## Important APIs and Data Structures

It declares global `psp_devs` xarray and `psp_devs_lock`, device lifetime functions `psp_dev_free()` and `psp_dev_check_access()`, netlink notification `psp_nl_notify_dev()`, association helpers such as `psp_assoc_create()`, `psp_dev_get_for_sock()`, TX key deletion, RX/TX socket association setup, and key rotation notification. Inline helpers are `psp_dev_get()`, `psp_dev_tryget()`, `psp_dev_put()`, and `psp_dev_is_registered()`.

## Control Flow

The header provides inline reference-count control: get increments, tryget increments only nonzero refs, put frees through `psp_dev_free()` when the last ref drops. `psp_dev_is_registered()` asserts the device lock and checks whether operations are still installed.

## Dependencies

It depends on list, lockdep, mutex, network namespace generic support, public `<net/psp.h>` types, and sockets. The declared functions are implemented across PSP core and related files.

## Integration Points

`psp_main.c` owns the global device registry and implements core device helpers. Generated and handwritten netlink code use this header to lock/look up devices and emit notifications. Socket association code uses the association prototypes to attach PSP state to sockets.

## Risks

Reference counting and lock ordering are critical. `psp_devs_lock` protects the xarray, then each `psp_dev` lock protects instance state. `psp_dev_is_registered()` only makes sense under the instance lock; using it without that lock can race unregister. Any change to prototypes here affects generated netlink glue and drivers using public PSP APIs.

## Test and Build Signals

Build should catch cross-file prototype drift. Runtime validation should exercise device create/unregister, refcount hold/release during netlink operations, association setup/teardown, and key rotation while unregister races are present.
