# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_csi2.h

## Purpose
This header defines the CSI-2 receiver subdevice interface used by AtomISP PCI code. It provides pad constants, the CSI-2 device container, and prototypes for entity setup, bridge setup, firmware parsing, and timing configuration.

## Important APIs/Data Structures
`CSI2_PAD_SINK`, `CSI2_PAD_SOURCE`, and `CSI2_PADS_NUM` define the two-pad media entity shape. `struct atomisp_mipi_csi2_device` contains the V4L2 subdevice, media pads, active/try formats, control handler, and owning AtomISP device pointer.

The exposed APIs are `atomisp_csi2_set_ffmt`, `atomisp_mipi_csi2_init`, `atomisp_mipi_csi2_cleanup`, `atomisp_mipi_csi2_register_entities`, `atomisp_mipi_csi2_unregister_entities`, `atomisp_csi2_bridge_init`, `atomisp_csi2_bridge_parse_firmware`, and `atomisp_csi2_configure`.

## Control Flow
The header coordinates two flows: media entity setup via the CSI-2 implementation file and firmware-node bridge/asynchronous sensor discovery via `atomisp_csi2_bridge.c`. During stream-on, the configured AtomISP input causes `atomisp_csi2_configure` to program receiver timing.

## Dependencies
It depends on Linux GPIO/property headers, V4L2 subdev/control headers, and the external AtomISP UAPI/platform camera header. AtomISP device and subdevice types are forward-declared to keep compile dependencies manageable.

## Integration Points
`atomisp_internal.h` embeds an array of `struct atomisp_mipi_csi2_device` in `struct atomisp_device`. Subdevice link setup and input selection reference CSI-2 pads through these definitions. Device probing and firmware parsing use the bridge prototypes.

## Risks
This header fixes the CSI-2 entity to exactly two pads. Any change to media-graph topology, multiplexing, or decompression support needs coordinated updates in format propagation, link validation, and graph creation. Prototype changes ripple into AtomISP initialization and stream-on code.

## Test/Build Signals
Build success across `atomisp_csi2.c`, `atomisp_csi2_bridge.c`, `atomisp_internal.h`, and subdevice code validates the interface. Runtime validation comes from media graph enumeration, async sensor binding, and successful stream start on each camera port.
