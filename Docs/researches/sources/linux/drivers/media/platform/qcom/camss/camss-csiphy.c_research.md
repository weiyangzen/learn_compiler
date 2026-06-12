# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csiphy.c

## Purpose
This file implements the generic CSIPHY V4L2 subdevice: format negotiation, clock-rate selection, power sequencing, streaming entry/exit, media link setup, resource initialization, and entity registration. Hardware-specific register programming is delegated through `struct csiphy_hw_ops`.

## Important APIs/Data Structures
The exported format tables are `csiphy_formats_8x16`, `csiphy_formats_8x96`, and `csiphy_formats_sdm845`. Public entry points are `msm_csiphy_subdev_init()`, `msm_csiphy_register_entity()`, and `msm_csiphy_unregister_entity()`. Important local callbacks are `csiphy_set_power()`, `csiphy_set_stream()`, pad ops for enum/get/set format, and `csiphy_link_setup()`.

## Control Flow
Initialization binds the CAMSS pointer, id, resource ops, MMIO ranges, IRQ, clocks, timer-clock rate flags, and regulators. Power-on resumes runtime PM, enables supplies, calculates clock rates from sensor link frequency and lane count, enables clocks, enables IRQ, resets the PHY, and reads the hardware version. Streaming computes lane mask and link frequency, optionally routes a legacy clock mux to the linked CSID, then calls `lanes_enable`; stream-off calls `lanes_disable`. Format negotiation clamps sink dimensions to 1..8191, validates against the SoC format table, and mirrors the sink format to the source pad.

## Dependencies
This file depends on Linux clock/regulator/IRQ/runtime-PM APIs, platform resource lookup, V4L2 subdev/media APIs, and CAMSS helpers such as `camss_get_link_freq()`, `camss_add_clock_margin()`, `camss_enable_clocks()`, and `camss_disable_clocks()`. It also depends on CSID entities for link setup and CSID id extraction.

## Integration Points
The CSIPHY entity sits between sensor-side links and CSID. `csiphy_link_setup()` stores the target CSID id when enabling a source-pad link. The SoC resource table selects hardware ops and supported formats, while media-controller userspace drives `.s_power`, `.s_stream`, and pad format operations through the V4L2 subdev API.

## Risks
Clock-rate selection falls back to zero link frequency only during power setup, but stream-on requires a valid transmitter link frequency and returns `-EINVAL` otherwise. The source-pad try-format path references the sink pad and must stay aligned with pad constants. Clock-name matching is string-format based, so new SoCs can silently skip dynamic rate setting if resource names do not match expected patterns. Legacy clock-mux routing must be ordered before lane enabling, hence the explicit barrier.

## Test/Build Signals
Useful runtime signals include subdev registration as `msm_csiphyN`, successful IRQ request with `IRQF_NO_AUTOEN`, correct default 1920x1080 UYVY format propagation, no "Pixel clock is too high for CSIPHY" errors, and clean power/stream transitions. Build coverage should catch callback-table or resource-structure drift.
