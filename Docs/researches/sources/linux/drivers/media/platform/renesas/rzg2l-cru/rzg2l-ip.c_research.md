# Research: sources/linux/drivers/media/platform/renesas/rzg2l-cru/rzg2l-ip.c

## Purpose

`rzg2l-ip.c` implements the internal CRU image-processing V4L2 subdevice. It models the CRU IP block between the upstream CSI-2 receiver and the capture video node, manages supported bus/pixel formats, and starts or stops image processing in coordination with the remote subdevice.

## Important APIs/Data Structures

- `rzg2l_cru_ip_formats[]` maps supported media-bus codes to V4L2 formats, CSI-2 data types, image-converter register bits, and YUV/raw classification.
- Lookup helpers `rzg2l_cru_ip_code_to_fmt()`, `rzg2l_cru_ip_format_to_fmt()`, `rzg2l_cru_ip_index_to_fmt()`, and `rzg2l_cru_ip_fmt_supports_mbus_code()` are used by both the IP and video code.
- `rzg2l_cru_ip_s_stream()` bridges V4L2 stream calls to CRU hardware start/stop functions and the remote subdevice.
- `rzg2l_cru_ip_subdev_register()` and `_unregister()` manage media entity pads and subdevice registration.

## Control Flow

Registration initializes a two-pad subdevice named for the CRU instance, sets its entity function to a video pixel formatter, initializes sink/source pads, finalizes subdev state, and registers it with the CRU V4L2 device. Format set on the sink pad validates the media-bus code, clamps width and height to the active SoC limits, forces progressive field, copies colorimetry, and propagates the same format to the source pad. Source-pad set requests simply return the existing source format.

On stream enable, the subdevice calls remote `pre_streamon`, delays briefly, starts CRU image processing, then starts the remote stream. On stream disable, it stops the remote stream, calls remote `post_streamoff`, and stops CRU image processing.

## Dependencies

The file depends on V4L2 subdev state/media entity APIs, MIPI CSI-2 data type definitions, CRU register definitions, and hardware start/stop functions implemented in `rzg2l-video.c`.

## Integration Points

It connects `rzg2l-core.c` media graph construction to `rzg2l-video.c` capture programming. The video node validates its format against this subdevice source format and uses the shared format lookup helpers to program image-converter output mode.

## Risks

Stream sequencing has multiple failure points and must unwind remote pre-stream state and CRU hardware state exactly once. Format tables must stay consistent across bus codes, V4L2 fourcc values, CSI data types, and `ICnDMR` programming. Because source format mirrors sink format, any future scaling or conversion support would need explicit state changes here and matching video link validation updates.

## Test/Build Signals

Build signals include successful linkage of exported helpers into `rzg2l-cru.o`. Runtime signals include subdevice node registration, pad format enumeration, frame-size enumeration matching SoC limits, immutable CSI-2-to-IP and IP-to-video links, and STREAMON/OFF paths that start and stop the CRU without remote subdevice errors.
