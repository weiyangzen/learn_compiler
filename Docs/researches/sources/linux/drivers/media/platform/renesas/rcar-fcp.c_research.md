# Research: sources/linux/drivers/media/platform/renesas/rcar-fcp.c

## Purpose
This file implements the small shared driver for Renesas R-Car Frame Compression Processor instances. It registers FCP devices, exposes a symbol-based lookup API for other drivers, manages runtime PM references, and provides a soft-reset helper.

## Important APIs/data structures
- `struct rcar_fcp_device` stores the global list node, `struct device *`, and mapped MMIO base.
- `rcar_fcp_get()` searches the global `fcp_devices` list by device node and returns a referenced FCP or `-EPROBE_DEFER`.
- `rcar_fcp_put()` releases a reference obtained from `rcar_fcp_get()`.
- `rcar_fcp_get_device()` exposes the underlying device for DMA or PM relationships.
- `rcar_fcp_enable()` and `rcar_fcp_disable()` wrap runtime PM get/put and tolerate a NULL FCP.
- `rcar_fcp_soft_reset()` writes `RCAR_FCP_REG_RST_SOFTRST` and polls `RCAR_FCP_REG_STA_ACT`.

## Control flow
Probe allocates a device object, maps the first MMIO resource, sets maximum DMA segment size to `UINT_MAX`, enables runtime PM, appends the object to the global list under `fcp_lock`, and stores it as platform data. Remove deletes the object from the list and disables runtime PM. Consumers call `rcar_fcp_get()` after parsing an FCP phandle, enable the FCP before memory transfers, optionally soft-reset it, and disable/put it during cleanup.

## Dependencies
The file depends on platform-device probing, OF compatible matching, `devm_platform_ioremap_resource()`, runtime PM, DMA mapping helpers, `readl_poll_timeout()`, mutex/list infrastructure, and the exported declarations in `<media/rcar-fcp.h>`.

## Integration points
Other Renesas media/display blocks use this as a shared companion when their memory path goes through FCP. Integration is intentionally loose: consumers identify FCPs by device node, not by device links, and the exported API hides the internal platform driver.

## Risks
The global lookup returns `-EPROBE_DEFER` when the FCP node exists but has not probed yet, so consumers must propagate that error. Runtime PM enables are reference-counted; missed disables keep the FCP powered. `rcar_fcp_soft_reset()` assumes callers already enabled the device. The global list is protected by a mutex, but references depend on `get_device()` and remove ordering.

## Test/build signals
Build signals are successful linking of consumers against exported `rcar_fcp_*` symbols and compatible strings `renesas,fcpf` or `renesas,fcpv`. Runtime signals include consumer probe deferral resolving once FCP probes, balanced runtime PM usage, no soft-reset timeout errors, and successful media/display transfers through FCP-backed pipelines.
