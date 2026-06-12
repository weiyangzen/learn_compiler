# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_ioctl.h

## Purpose
This header exposes the AtomISP ioctl and streaming interface needed by file operations, subdevice setup, and other driver code.

## Important APIs/Data Structures
It declares `atomisp_output_fmts`, `atomisp_get_format_bridge`, `atomisp_get_format_bridge_from_mbus`, `atomisp_pipe_check`, `atomisp_alloc_css_stat_bufs`, `atomisp_start_streaming`, `atomisp_stop_streaming`, and `atomisp_ioctl_ops`.

Forward declarations cover `struct atomisp_device` and `struct atomisp_video_pipe`. The header includes `ia_css.h` because format bridge and streaming declarations are tied to CSS-visible types through included AtomISP structures.

## Control Flow
The header has no executable logic. It defines the connection between `video_ioctl2` dispatch, vb2 streaming callbacks, format mapping helpers, and guard checks used before mutating streaming settings.

## Dependencies
It depends on CSS headers and V4L2/vb2 types available from the surrounding include graph. Implementations are in `atomisp_ioctl.c`.

## Integration Points
`atomisp_fops.c` uses `atomisp_pipe_check`, statistic allocation, stream start/stop callbacks, and the ioctl operation table. Format setup code uses `atomisp_output_fmts` and bridge lookup helpers. `atomisp_subdev.c` reaches stream/buffer operations through the video pipe and vb2 setup.

## Risks
This is a small shared interface, so risks are mostly coupling and signature drift. Any change to `atomisp_pipe_check` semantics or stream callback prototypes affects both vb2 and ioctl behavior. Exposing the output format table as extern means consumers can rely on its order and contents.

## Test/Build Signals
Build success across `atomisp_fops.c`, `atomisp_ioctl.c`, and format code validates the declarations. Runtime validation is through normal V4L2 ioctl dispatch and vb2 streaming callbacks.
