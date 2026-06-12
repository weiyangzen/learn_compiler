# Research: sources/linux/drivers/usb/misc/onboard_usb_dev_pdevs.c

## Purpose
This file exports helper APIs that create and destroy platform devices for supported onboard USB devices discovered as child nodes of a USB hub in device tree.

## Important APIs/data structures
`struct pdev_list_entry` links a created `platform_device` into a caller-owned list. `of_is_onboard_usb_dev()` checks a node against `onboard_dev_match`. Exported GPL APIs are `onboard_dev_create_pdevs()` and `onboard_dev_destroy_pdevs()`.

## Control flow
`onboard_dev_create_pdevs()` returns early if the parent hub has no OF node or if a root hub call comes from a non-primary HCD. It scans each child port, obtains the USB device-tree child node, skips unsupported nodes, handles `peer-hub` phandles to avoid duplicate platform devices, creates a platform device under the parent hub device, and stores it in the supplied list.

`onboard_dev_destroy_pdevs()` walks the list, removes each entry, destroys the platform device, and frees the list node.

## Dependencies
The file depends on USB core, USB HCD primary/secondary helpers, OF USB helpers, OF platform device creation/destruction, lists, and the match table in `onboard_usb_dev.h`. It also includes the public `linux/usb/onboard_dev.h` declaration surface.

## Integration points
USB hub code can call these helpers to instantiate platform devices for onboard USB child nodes. Created platform devices bind to `onboard-usb-dev` in `onboard_usb_dev.c`. The peer-hub logic integrates dual-speed physical hubs represented by multiple USB devices into one platform power controller.

## Risks
Duplicate suppression depends on correct primary-HCD checks and `peer-hub` phandles. Allocation failure after creating a platform device destroys that device but does not report an error to the caller, so missing platform devices may only be visible through logs. Child node references must be released on every path, which this function handles through the `node_put` label.

## Test/build signals
Build signals include exported symbols and successful linking with hub/onboard support. Runtime signals include one platform device per supported onboard device, no duplicates for root-hub or peer-hub cases, proper list ownership, and complete cleanup through `onboard_dev_destroy_pdevs()`.
