# Research: sources/linux/drivers/net/wireless/marvell/libertas_tf/deb_defs.h

## Purpose
`deb_defs.h` defines Thinfirm debug categories and logging macros. It centralizes conditional debug output for command, RX/TX, USB, firmware, macops, and other driver areas.

## Important APIs/data structures
Important items are the `LBTF_DEB_*` bit masks, external `lbtf_debug`, `LBTF_DEB_LL`, category macros such as `lbtf_deb_cmd`, `lbtf_deb_usb`, `lbtf_deb_rx`, enter/leave helpers, and `lbtf_deb_hex`. `DRV_NAME` defaults to `libertas_tf` unless a source file defines it first.

## Control flow
When `CONFIG_LIBERTAS_THINFIRM_DEBUG` is enabled, debug macros emit `printk(KERN_DEBUG ...)` only when `lbtf_debug` contains the requested category bits. Without debug enabled, most macros compile to no-ops.

## Dependencies
It depends on Linux spinlock include indirectly for driver context and on `print_hex_dump_bytes` availability for hex dumps. It is controlled by `CONFIG_LIBERTAS_THINFIRM_DEBUG`.

## Integration points
`cmd.c` and `if_usb.c` use these macros heavily. `if_usb.c` overrides `DRV_NAME` to `lbtf_usb` before including Thinfirm headers, affecting log prefixes.

## Risks
Debug macros evaluate format arguments only in debug builds, so side effects inside arguments would behave differently across configs. `lbtf_deb_hex` builds a `newprompt` but passes `prompt` to `print_hex_dump_bytes`, a minor inconsistency relevant to log labeling.

## Test/build signals
Build signals are successful compilation with debug enabled and disabled. Runtime signals are category-filtered logs appearing when `lbtf_debug` bits are set and absent when disabled or not selected.
