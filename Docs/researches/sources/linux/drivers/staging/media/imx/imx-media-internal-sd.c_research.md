# Research: sources/linux/drivers/staging/media/imx/imx-media-internal-sd.c

## Purpose

`imx-media-internal-sd.c` describes and registers the IPU-internal media subdevices and links that are not discovered through device tree as ordinary async external devices. It creates the internal topology around CSI, VDIC, IC PRP, PRPENC, and PRPVF blocks.

## Important APIs and Data Structures

The static `int_subdev[]` table maps each `NUM_IPU_SUBDEVS` slot to a group ID, optional synchronous register/unregister callbacks, and a per-pad list of internal links. `struct internal_link` describes local pad, remote internal subdevice index, and remote pad. `struct internal_pad` stores up to eight links for one pad.

The public functions are `imx_media_register_ipu_internal_subdevs()` and `imx_media_unregister_ipu_internal_subdevs()`.

## Control Flow

When an IPU CSI subdevice binds, the top-level media driver calls `imx_media_register_ipu_internal_subdevs()`. The function obtains the parent IPU, validates IPU number, records the IPU in `imxmd->ipu[]`, registers synchronous internal subdevices that have callbacks and are not already registered, and then iterates over all registered internal and CSI subdevices to create the source-to-sink media links from `int_subdev[]`.

`create_internal_link()` avoids duplicate links with `media_entity_find_link()` before creating a pad link. On registration failure, the code unwinds only subdevices registered during that pass. On link creation failure after registration, it unlocks and unregisters all IPU internal subdevices through the common unregister function.

Unregistration iterates both possible IPUs and all internal subdevice slots, calling each registered subdevice's unregister callback when available.

## Dependencies

This file depends on platform devices, V4L2 subdevice registration APIs indirectly through callback pointers, IPUv3 device data, media pad link creation, group IDs, pad index enums, and register/unregister functions declared in `imx-media.h`.

## Integration Points

`imx-media-dev.c` triggers registration from the async bound callback for CSI subdevices. The registered internal subdevices are VDIC and IC blocks from `imx-media-vdic.c` and IC code outside this listed subset. CSI entries exist in the table only to describe links from already-bound CSI subdevices to internal blocks.

## Risks

The topology is hard-coded. Any pad enum change or subdevice count change must be reflected in `int_subdev[]` or links will be wrong. Registration deliberately drops `imxmd->mutex` while calling subdevice register/unregister callbacks, which avoids callback deadlocks but requires the state table to remain coherent across relock. Error unwind for link failures unregisters all internal subdevices, which may affect another CSI path on the same media device.

## Test and Build Signals

Build signals are successful resolution of `imx_media_vdic_register()`, `imx_media_ic_register()`, and matching unregister helpers. Runtime signals include one set of internal subdevices per IPU, duplicate-safe registration when both CSI0 and CSI1 bind, expected media links CSI to VDIC/IC and VDIC/IC PRP to PRPENC/PRPVF, and full cleanup on driver remove.
