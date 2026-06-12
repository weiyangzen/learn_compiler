# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_proc.h

## Purpose
Defines the public internal contract for the Allwinner sun6i ISP processing subdevice. It names the processing entity, its media pads, supported media-bus format metadata, async source tracking, and setup/cleanup entry points used by the rest of the ISP driver.

## Important APIs/Data Structures
`SUN6I_ISP_PROC_NAME` identifies the subdevice. `enum sun6i_isp_proc_pad` defines CSI sink, parameters sink, and video source pads. `struct sun6i_isp_proc_format` maps media bus codes to hardware input format and YUV ordering values. `struct sun6i_isp_proc_source` and `struct sun6i_isp_proc_async_subdev` track V4L2 async endpoints. `struct sun6i_isp_proc` owns the V4L2 subdev, pads, notifier, current mbus format, format mutex, and two CSI sources.

## Control Flow
The header has no executable flow, but it exposes the lifecycle expected by users: `sun6i_isp_proc_setup()` builds the processing subdevice and async graph, `sun6i_isp_proc_cleanup()` tears it down, `sun6i_isp_proc_format_find()` resolves a media bus code, and `sun6i_isp_proc_dimensions()` returns active dimensions from the configured format.

## Dependencies
Depends on V4L2 device, V4L2 fwnode, media pad, async notifier, mutex, and media-bus frame-format types. It forward-declares `struct sun6i_isp_device` to avoid pulling in the full ISP device definition.

## Integration Points
Sits between the sensor/CSI side and ISP capture/parameter paths. The pad numbering is the media graph contract that other sun6i ISP files must use when creating links or routing parameter metadata into the processor.

## Risks
Pad indexes are ABI-like within the driver; mismatches cause broken media links. The `mbus_format` requires `lock` protection. CSI0/CSI1 source fields assume two possible upstream CSI providers, so future hardware with a different topology would need structure changes.

## Test/Build Signals
Build failures would show as missing V4L2/media types or mismatched declarations for the setup, cleanup, dimensions, or format lookup functions. Runtime signals are media graph registration success and stable format negotiation through the processing subdevice.
