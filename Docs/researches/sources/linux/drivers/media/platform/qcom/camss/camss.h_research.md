# Research: sources/linux/drivers/media/platform/qcom/camss/camss.h

## Purpose

This header defines the top-level CAMSS core data model and public helper interfaces shared across the Qualcomm camera subsystem driver.

## Important APIs/Data Structures

- `struct camss_subdev_resources` is the common resource container for regulators, clocks, reset clocks, clock rates, register names, interrupts, and a union of CSIPHY/CSID/VFE-specific resources.
- `struct resources_icc`, `struct icc_bw_tbl`, and `struct resources_wrapper` describe interconnect bandwidth and wrapper MMIO resources.
- `enum camss_version` identifies supported CAMSS SoC families.
- `struct camss_resources` groups one SoC's resource arrays, counts, interconnect paths, power-domain name, and optional wrapper resource.
- `struct camss` is the top-level runtime object containing V4L2/media devices, async notifier, device pointer, subdevice arrays, CSID wrapper base, refcount, genpd state, ICC paths, and selected resources.
- `struct camss_camera_interface` and `struct camss_async_subdev` store parsed external endpoint CSI-2 wiring.
- `struct camss_clock` wraps a clock, name, supported frequencies, and frequency count.
- `struct parent_dev_ops` lets child blocks request parent device power/base access.

Public helper declarations cover clock margins/enabling, sensor pad lookup, link frequency and pixel clock retrieval, power-domain routing, VFE get/put, cleanup, buffer completion, and register updates.

## Control Flow

The platform driver allocates `struct camss`, selects a `struct camss_resources`, allocates module arrays based on resource counts, and passes `camss_subdev_resources` entries to each module. During streaming and format negotiation, lower-level blocks use helper APIs declared here to find sensors, read pixel clocks, route register updates, and notify VFE buffer completion.

## Dependencies

The header includes Linux device/types, V4L2 async/device/subdev APIs, media device/entity APIs, and CAMSS module headers for CSID, CSIPHY, ISPIF, VFE, and format metadata. This makes it the central include for most CAMSS implementation files.

## Integration Points

`camss.c` implements the declared helpers and owns `struct camss`. `camss-vfe.c`, `camss-video.c`, CSID, CSIPHY, and ISPIF code use these definitions to share resource descriptions and runtime state. Device-tree resource matching ultimately produces the `camss_resources` consumed by every subdevice.

## Risks

Fixed limits such as `CAMSS_RES_MAX`, `CAMSS_INIT_BUF_COUNT`, and `ICC_SM8250_COUNT` must match the largest supported resource tables. Because `camss_subdev_resources` uses a union, code must read the member matching the block type. Version enum values are used for hardware conditionals across files, so adding a new SoC requires updating multiple switch statements and resource selections.

## Test/Build Signals

Compile signals include all CAMSS modules agreeing on struct layouts and helper prototypes. Runtime signals include resource tables fitting within `CAMSS_RES_MAX`, correct endpoint parsing into `camss_async_subdev`, proper clock/interconnect setup, and successful calls through `camss_buf_done()` and `camss_reg_update()` during capture.
