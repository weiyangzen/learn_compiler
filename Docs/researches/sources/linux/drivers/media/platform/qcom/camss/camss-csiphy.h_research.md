# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csiphy.h

## Purpose
This header defines the CSIPHY subdevice state, lane configuration, hardware operation table, resources, and public registration/init entry points for the Qualcomm CAMSS CSI physical layer.

## Important APIs/Data Structures
Pad constants define one sink and one source pad. `struct csiphy_lane`, `struct csiphy_lanes_cfg`, `struct csiphy_csi2_cfg`, and `struct csiphy_config` capture CSI-2 lane positions, polarity, combo mode, and selected CSID routing. `struct csiphy_format_info` and `struct csiphy_formats` store media-bus code to bpp mappings used for clock/link calculations. `struct csiphy_hw_ops` abstracts hardware-version operations: lane mask calculation, version read, reset, lane enable/disable, ISR, and per-instance init. `struct csiphy_device` owns the V4L2 subdev, media pads, MMIO bases, IRQ, clocks, supplies, active formats, and selected hardware resources.

## Control Flow
The header is declarative. Runtime flow is driven by `msm_csiphy_subdev_init()`, `msm_csiphy_register_entity()`, and `msm_csiphy_unregister_entity()`, while hardware-specific files plug their callbacks into `struct csiphy_hw_ops`.

## Dependencies
The file depends on Linux clocks and interrupts, media-entity, V4L2 device/subdev, and V4L2 media-bus definitions. It forward-declares `struct camss_subdev_resources` and `struct csiphy_device` to avoid full include coupling.

## Integration Points
The main CAMSS probe code provides `camss_subdev_resources`, then CSIPHY init binds resources to this per-instance state. CSID integration happens through media links: CSIPHY stores `cfg.csid_id` once the source pad is linked to a CSID. Hardware-version implementations export `csiphy_ops_2ph_1_0` or `csiphy_ops_3ph_1_0`, and SoC resource tables export format sets such as `csiphy_formats_sdm845`.

## Risks
Lane configuration pointers are owned outside `struct csiphy_device`, so lifetime and validation must be handled before streaming. Hardware callbacks assume valid MMIO and clock state. The `rate_set` array must stay aligned with `clock`, and format tables must be non-empty because lookup fallback code uses the first entry.

## Test/Build Signals
Build signals include successful linkage of the external ops/format symbols. Runtime validation should show CSIPHY subdev registration, correct media pad links to CSID, successful power-on reset/version read, and lane enable/disable without CSI error interrupts.
