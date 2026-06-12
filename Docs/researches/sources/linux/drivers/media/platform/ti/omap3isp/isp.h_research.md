# Research: sources/linux/drivers/media/platform/ti/omap3isp/isp.h

## Purpose
Defines the OMAP3 ISP core data model and exported helper interface shared by ISP submodules. It centralizes memory resource identifiers, SBL/subclock resource bits, revision constants, register access helpers, runtime reference helpers, pipeline helpers, and the aggregate `struct isp_device`.

## Important APIs/data structures
- `enum isp_mem_resources` indexes MMIO base pointers for main, CCP2, CCDC, histogram, H3A, preview, resizer, SBL, CSI2, and CSIPHY blocks.
- `enum isp_sbl_resource` and `enum isp_subclk_resource` define shared-buffer logic and submodule clock ownership bits.
- `struct isp_res_mapping` maps hardware revisions to MMIO offsets and PHY type.
- `struct isp_reg` supports context save/restore token lists.
- `struct isp_xclk` wraps a clock provider backed by ISP timing-control registers.
- `struct isp_device` aggregates V4L2/media devices, notifier, device/resources, MMIO bases, syscon, IOMMU mapping, locks, refcount, clocks, XCLKs, all submodule instances, and active SBL/subclock bitmasks.
- `struct isp_async_subdev` couples a V4L2 async connection with parsed ISP bus configuration.
- Inline register helpers provide raw read/write, clear, set, and clear/set operations.

## Control flow
- The header itself has no standalone runtime flow, but it defines the shared control surface used by submodules to acquire ISP resources, synchronize stops, configure the bridge, manage SBL/subclocks, and access registers.
- `v4l2_subdev_to_bus_cfg()` maps a bound sensor subdevice back to its async bus configuration.
- `isp_pad_buffer_type()` maps media pads to capture or output buffer types for video-node setup.

## Dependencies
Includes media entity, V4L2 async/device, clock provider, device, IO, platform-device, waitqueue, and local ISP submodule headers. As a central header, it creates compile-time coupling among CCDC, preview, resizer, CSI2, CCP2, CSIPHY, statistics, and register definitions.

## Integration points
Included by core and submodule C files. Submodules use `to_isp_device()`, register helpers, `omap3isp_get/put()`, subclock/SBL APIs, module synchronization helpers, and the shared `struct isp_device` fields to integrate with the core.

## Risks
Because this header includes many submodule headers and embeds their state in `struct isp_device`, changes have broad rebuild and ABI-internal impact. Raw register helpers perform no locking or runtime-power checks, so callers must ensure the ISP is powered and serialized. Resource enum ordering must stay consistent with revision offset tables in `isp.c`.

## Test/build signals
Compilation of every OMAP3 ISP object validates struct layout and prototypes. Runtime signals are indirect: submodules can read/write correct MMIO ranges, clocks/SBL bits are tracked coherently, and async bus configuration lookup works for bound sensors.
