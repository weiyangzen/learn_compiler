# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-interface.c

## Purpose
This file implements the generic CIF interface bridge subdevice used by DVP and MIPI inputs. It owns sink/source pad format propagation, stream routing, crop selection, upstream stream enable/disable forwarding, async endpoint discovery, and interface subdevice registration.

## Important APIs/data structures
The exported APIs are `rkcif_interface_register()`, `rkcif_interface_unregister()`, and `rkcif_interface_find_input_fmt()`. The implementation operates on `struct rkcif_interface`, `struct rkcif_remote`, `struct v4l2_subdev_state`, route tables, and interface pads `RKCIF_IF_PAD_SINK` and `RKCIF_IF_PAD_SRC`.

## Control flow
Format setting is accepted on the sink pad, canonicalized through the interface input-format table, copied to the matching source stream, and resets the source crop to full frame. Source-pad format reads mirror the active state. Selection handlers expose and update source-pad crops. Routing validation only accepts 1:1 routes and limits source stream IDs to `RKCIF_ID_MAX`. Stream enable applies crop to DVP ID0 or every active MIPI route, translates source stream masks to sink masks, then enables the remote upstream subdev. Disable performs the reverse upstream call.

## Dependencies
This file depends on `rkcif-common.h` and `rkcif-interface.h`. It uses V4L2 subdev active-state, stream routing, fwnode endpoint parsing, async notifier, and media entity helpers.

## Integration points
DVP and MIPI capture files fill `interface->type`, format tables, crop callbacks, and stream arrays before calling `rkcif_interface_register()`. `rkcif-dev.c` owns the async notifier that receives remote endpoint connections registered here. `rkcif-stream.c` validates links against interface source-pad stream formats.

## Risks
The local source has a duplicated `.source_pad` initializer in the default route. DVP crop is documented in code as one setting for all IDs, which can conflict with multi-ID DVP variants if enabled. Stream enable assumes a connected remote pad exists; missing links can fail through media helpers.

## Test/build signals
Tests should cover default state initialization for DVP and MIPI, route validation across stream IDs, crop propagation, media graph link creation from firmware endpoints, and stream enable/disable translation to upstream pads.
