# Research: sources/linux/drivers/media/platform/qcom/camss/camss-ispif.h

## Purpose
This header defines the ISPIF bridge state and public API for older CAMSS platforms where CSID output is routed through ISPIF before VFE input.

## Important APIs/Data Structures
Pad constants define sink/source pads for each ISPIF line, and `MSM_ISPIF_VFE_NUM` declares support for two VFE hardware instances. `enum ispif_intf` names PIX0, RDI0, PIX1, RDI1, and RDI2 interfaces. `struct ispif_intf_cmd_reg` caches per-VFE command register values. `struct ispif_line` represents one V4L2 subdev line with CSID id, VFE id, selected interface, pads, formats, and supported media-bus codes. `struct ispif_device` owns MMIO bases, IRQ, clocks, reset completions, power/config locks, line array, and parent CAMSS pointer.

## Control Flow
The header declares `msm_ispif_subdev_init()`, `msm_ispif_register_entities()`, and `msm_ispif_unregister_entities()`. The implementation registers one subdevice per ISPIF line and fills line routing fields during media link setup.

## Dependencies
It includes Linux clock and media/V4L2 entity headers. It forward-declares `struct camss_subdev_resources` for resource-table initialization.

## Integration Points
ISPIF sits between CSID and VFE entities. Link setup stores the upstream CSID id on the sink side and downstream VFE id/line interface on the source side. The main CAMSS device owns the optional `camss->ispif` pointer and calls these APIs only on SoCs that include the ISPIF block.

## Risks
The cached command registers and power count are shared across all lines, so locking discipline in the implementation is essential. Interface enum values are used in bit shifts for command construction, making enum ordering part of the hardware contract.

## Test/Build Signals
Build signals include successful inclusion by `camss-ispif.c` and CAMSS core resource code. Runtime signals include one registered `msm_ispifN` subdev per line, correct media links to CSID/VFE, successful reset completions for VFE0/VFE1, and no busy/timeout errors during stream stop.
