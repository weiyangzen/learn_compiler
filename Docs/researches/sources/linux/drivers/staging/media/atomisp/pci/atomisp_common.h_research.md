# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_common.h

## Purpose

`atomisp_common.h` provides small shared definitions used by AtomISP command, format, and compatibility code. In this subset it mainly supplies global debug/padding knobs, CSS/ISP constants, and common pixel-format data structures that bridge V4L2 formats, media-bus codes, and CSS frame formats.

## Important APIs and Data Structures

- Global declarations: `dbg_level`, `dbg_func`, `pad_w`, and `pad_h` are external tuning/debug variables used by command code, especially padding calculations.
- Padding and CSS constants: `ISP2400_MIN_PAD_W`, `ISP2400_MIN_PAD_H`, `CSS_DTRACE_VERBOSITY_LEVEL`, `CSS_DTRACE_VERBOSITY_TIMEOUT`, `MRFLD_MAX_ZOOM_FACTOR`, and `ATOMISP_CSS_ISP_PIPE_VERSION_2_7` define common numeric behavior for ISP/CSS paths.
- `struct atomisp_format_bridge` is the key format-translation record. It maps one V4L2 `pixelformat` to bit `depth`, media-bus `mbus_code`, CSS `sh_fmt`, human-readable `description`, and a `planar` layout flag.
- `struct atomisp_fmt` stores concrete format layout results: pixel format, depth, bytes per line, frame size, image size, dimensions, and bayer order.

## Control Flow

This header has no executable control flow. Its data structures participate in command flow when `atomisp_cmd.c` looks up a format bridge, fills `struct v4l2_pix_format`, calculates pixel depth or padding, rejects raw mismatches, and configures CSS output formats. The external padding variables feed `atomisp_get_padding()`, which combines sensor crop/binning state with minimum ISP2400 padding requirements.

## Dependencies

The file includes the AtomISP UAPI header, Linux media-bus definitions, videobuf2 V4L2 definitions, `atomisp_compat.h`, and `ia_css.h`. That makes `enum ia_css_frame_format` available for `struct atomisp_format_bridge` and ties common format declarations to the CSS compatibility layer.

Within the listed subset, `atomisp_cmd.c` consumes `struct atomisp_format_bridge`, `ISP2400_MIN_PAD_W`, `ISP2400_MIN_PAD_H`, and `MRFLD_MAX_ZOOM_FACTOR`; `atomisp_cmd.h` refers to `struct atomisp_format_bridge` in format lookup prototypes.

## Integration Points

- Format tables elsewhere in the AtomISP driver can instantiate `struct atomisp_format_bridge` entries consumed by command-layer format negotiation.
- V4L2-facing code depends on the `pixelformat`, `depth`, `bytesperline`, and `sizeimage` interpretation implied by these structures.
- CSS-facing code depends on the `sh_fmt` mapping to select the right `ia_css_frame_format`.
- Sensor/media-bus negotiation depends on `mbus_code` to align requested output formats with sensor pad formats.

## Risks

- Incorrect `depth` or `planar` values propagate directly into `bytesperline` and `sizeimage` calculations, which can break vb2 buffer sizing or CSS frame configuration.
- Incorrect `mbus_code` or `sh_fmt` mappings can make the sensor, AtomISP subdev, and CSS disagree about image layout.
- The global padding variables are externally mutable and affect format negotiation; unexpected values can change requested sensor resolution and ISP crop behavior.
- Including `atomisp_compat.h` from a common header increases coupling and can amplify rebuild or dependency-order problems.

## Test/Build Signals

- Build success verifies that CSS enum and AtomISP UAPI types are visible where this header is included.
- Format enumeration and try/set format tests should confirm that bridge records produce expected `bytesperline`, `sizeimage`, media-bus codes, and CSS formats.
- Padding-sensitive tests should compare ISP2400 versus ISP2401 behavior and raw bayer-order padding effects.
