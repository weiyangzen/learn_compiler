# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_csi2.c

## Purpose
This file implements the AtomISP MIPI CSI-2 receiver subdevice entities and ISP2401 CSI-2 timing configuration. It exposes V4L2 subdev pad operations for each CSI-2 port and initializes one media entity per AtomISP camera port.

## Important APIs/Data Structures
The central object is `struct atomisp_mipi_csi2_device`, defined in the header, containing a `v4l2_subdev`, two media pads, per-pad formats, a control handler, and a back-pointer to `struct atomisp_device`.

Important functions include `atomisp_csi2_set_ffmt`, `atomisp_mipi_csi2_init`, `atomisp_mipi_csi2_register_entities`, `atomisp_mipi_csi2_unregister_entities`, and `atomisp_csi2_configure`. Static pad operations implement media-bus code enumeration, get-format, set-format, and link validation.

For timing, `atomisp_csi2_configure_calc` computes receiver delay-count register values from MIPI link frequency and coefficient tables. `atomisp_csi2_configure_isp2401` writes clock/data lane TERMEN and SETTLE delays through `atomisp_css2_hw_store_32`.

## Control Flow
Initialization calls `atomisp_csi2_bridge_init` first, then iterates over `ATOMISP_CAMERA_NR_PORTS`, assigns the owning ISP pointer, and initializes each CSI-2 subdevice entity. Entity setup names the subdevice by port, configures source/sink pads, marks it as `MEDIA_ENT_F_VID_IF_BRIDGE`, initializes pad formats to the first supported AtomISP input code, and registers pads with the media core.

Format setting is sink-driven. On the sink pad, the requested code is validated against `atomisp_in_fmt_conv`, width and height are clamped, and field is copied. The sink format is then propagated to the source pad with `V4L2_FIELD_ANY` so it can match the ISP sink. On the source pad, the format is currently a copy of the sink format; DPCM decompression is noted as a FIXME.

When streaming starts, `atomisp_csi2_configure` only acts on ISP2401 hardware. It reads the current sensor's `V4L2_CID_LINK_FREQ`, computes timing values, selects the active AtomISP camera port, and writes per-lane CSI-2 receiver registers for that port.

## Dependencies
This file depends on V4L2 subdev/media-entity APIs, AtomISP input format conversion tables from `atomisp_subdev.c`, hardware constants from `atomisp-regs.h`, device/input state from `atomisp_internal.h`, and CSS MMIO write support from the compatibility layer.

## Integration Points
`atomisp_mipi_csi2_init` is part of AtomISP device initialization. `atomisp_csi2_bridge_init` and firmware parsing in `atomisp_csi2_bridge.c` create firmware graph endpoints that connect sensors to these CSI-2 entities. `atomisp_ioctl.c` calls `atomisp_csi2_configure` during stream-on after CSS setup and before sensor streaming begins.

## Risks
Timing configuration depends on valid sensor link-frequency controls; missing controls fall back to default timing values. Port/lane tables are fixed and must match hardware. Format propagation currently ignores decompression and may not model compressed CSI-2 formats accurately. Empty cleanup suggests entity teardown relies mostly on unregister paths and may not unwind partially initialized state beyond media cleanup.

## Test/Build Signals
Build requires V4L2 subdev-state APIs and AtomISP register definitions. Runtime signals include successful media-entity registration for every port, valid format propagation across sink/source pads, successful sensor-to-CSI-to-ISP link validation, and working stream-on on ISP2401 hardware with no CSI receiver timing errors.
