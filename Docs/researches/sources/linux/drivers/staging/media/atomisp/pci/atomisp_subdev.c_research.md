# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_subdev.c

## Purpose
This file implements the AtomISP ISP V4L2 subdevice, media pads, format/selection handling, event subscription, control creation, video-pipe initialization, and subdevice registration/cleanup. It is the bridge between sensor/CSI media graph formats and CSS input/output configuration.

## Important APIs/Data Structures
`atomisp_in_fmt_conv` maps media-bus codes to bit depth, compressed depth, AtomISP input format, and CSS bayer order. `compressed_codes` maps DPCM compressed 10-bit bayer codes back to uncompressed codes.

Exported helpers include `atomisp_subdev_uncompressed_code`, `atomisp_subdev_is_compressed`, `atomisp_find_in_fmt_conv`, `atomisp_find_in_fmt_conv_by_atomisp_in_fmt`, `atomisp_subdev_format_conversion`, `atomisp_subdev_get_rect`, `atomisp_subdev_get_ffmt`, `atomisp_subdev_set_selection`, `atomisp_subdev_set_ffmt`, `atomisp_subdev_cleanup_pending_events`, `atomisp_subdev_unregister_entities`, `atomisp_subdev_register_subdev`, and `atomisp_subdev_init`.

The file defines V4L2 subdev core and pad operations, media entity link setup, custom controls for run mode, VF postprocess mode, continuous viewfinder, continuous raw buffer size, raw-buffer locking, and digital zoom disabling.

## Control Flow
Format conversion helpers first classify incoming media-bus codes and compression. Pad format set on the sink validates the requested code against `atomisp_in_fmt_conv`, stores the format, propagates dimensions through crop/compose selection, and for ACTIVE formats updates CSS input resolution, binning factor, bayer order, input format, and default ISYS configuration. Source-pad format setting currently updates only the source code.

Selection handling supports crop on the sink pad and compose on the source pad. Sink crop is based on sink format dimensions, optional padding removal for raw-to-non-raw conversion, and optional DVS slack removal in video mode. It cascades to source compose unless `KEEP_CONFIG` is set, updates CSS effective resolution, and sets video DVS envelope. Source compose updates scaling intent, YUV downscale flag, format dimensions, and CSS effective resolution based on aspect-ratio crop logic.

Event subscription accepts frame sync/end and AtomISP-specific statistic, metadata, pause, reset, and acceleration events. Frame-sync subscription is rejected when CSS SOF events are not valid for the current input mode.

Media link setup allows only changes on the ISP sink pad. Link disable powers off the corresponding sensor; link enable selects the input matching the remote CSI receiver source pad.

Entity initialization builds the "Atom ISP" subdevice with sink/source pads, default SBGGR10 formats, media ops, the capture video pipe, video node, control handler, and raw-buffer bitmap lock. Cleanup frees controls and media entities; unregister also unregisters the subdev and video node.

## Dependencies
This file depends on V4L2 subdev/event/media/vb2 APIs, AtomISP command/common/compat/fops/ioctl headers, CSS configuration helpers, and video-node initialization from `atomisp_video_init`/`atomisp_video_unregister`.

## Integration Points
CSI-2 source pads connect to the ISP sink pad through media graph links. `atomisp_ioctl.c` relies on subdevice formats and selections for stream configuration and frame-size behavior. `atomisp_compat_css20.c` consumes the CSS settings mutated here. `atomisp_fops.c` uses the initialized video pipe and vb2 queue.

## Risks
Selection logic carries many mode-specific assumptions, especially around DVS slack, raw-to-YUV padding, VFPP disabled modes, aspect-ratio cropping, and CSS effective resolution. Source format setting does not fully validate or configure output format by itself. Event cleanup walks devnode file handles and assumes the subdev devnode exists. Link setup powers sensors during media graph changes, so bad link state can affect hardware power.

## Test/Build Signals
Build requires all V4L2 subdev-state APIs and AtomISP CSS helper declarations. Runtime signals include media graph showing Atom ISP with two pads and one capture node, successful pad format and selection propagation, visible custom controls, valid input switching through media links, event subscription behavior, and stream output matching requested crop/compose settings.
