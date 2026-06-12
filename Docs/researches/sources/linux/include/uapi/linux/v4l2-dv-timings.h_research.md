# Research: sources/linux/include/uapi/linux/v4l2-dv-timings.h

## Purpose
`v4l2-dv-timings.h` provides predefined digital-video timing initializers for V4L2. These macros describe standard CEA-861, DMT, and SDI timings as `struct v4l2_dv_timings` initializer data for HDMI, display, capture, and transmitter/receiver drivers.

## Important APIs/Data Structures
The helper macro `V4L2_INIT_BT_TIMINGS` builds the `.bt` member of a V4L2 BT.656/1120 timing structure, with a compatibility workaround for older GCC anonymous-union initialization. The exported timing macros include `V4L2_DV_BT_CEA_640X480P59_94`, many CEA 480/576/720/1080/2160 presets, DMT PC-display presets from low resolutions through 4096x2160 reduced blanking, and `V4L2_DV_BT_SDI_720X487I60`. The initializer fields encode width, height, interlacing, sync polarity, pixel clock, porch/sync lengths, standards flags, capability flags, aspect ratio, and CEA/HDMI VIC identifiers when present.

## Control Flow
The file has no runtime flow. Compile-time behavior expands a named timing macro into a complete aggregate initializer. Drivers or userspace helpers can compare, enumerate, or assign these initializers when matching detected timings or constructing a timing list.

## Dependencies
This header assumes the V4L2 digital-video timing types and constants such as `V4L2_DV_BT_656_1120`, `V4L2_DV_BT_STD_CEA861`, `V4L2_DV_BT_STD_DMT`, and `V4L2_DV_FL_*` are available from the including context, typically `videodev2.h`. It does not include those definitions itself.

## Integration Points
Integration is with V4L2 DV timing ioctls and helpers used by video receivers, transmitters, bridges, and HDMI/SDI-related drivers. `v4l2-subdev.h` exposes sub-device DV timing ioctls that use the same `struct v4l2_dv_timings` payload shape.

## Risks
The macro initializers are ABI-like constants but not standalone type definitions. Including this header without the proper V4L2 timing definitions will fail. Another risk is subtle timing data corruption: porch values, pixel clocks, flags such as `V4L2_DV_FL_HALF_LINE`, reduced-frame-rate flags, and VIC IDs have external standard meaning and should not be regenerated approximately.

## Test/Build Signals
Signals include compiling drivers that instantiate each timing macro, DV timing enumeration tests, HDMI/SDI mode-detection tests that match these presets, and static checks that the initializer syntax works across supported compilers. A useful parser test is confirming aliases such as DMT 640x480p60 mapping to the CEA 640x480p59.94 macro are preserved.
