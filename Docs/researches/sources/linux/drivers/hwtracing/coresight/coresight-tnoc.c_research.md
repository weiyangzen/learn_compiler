# Research: sources/linux/drivers/hwtracing/coresight/coresight-tnoc.c

## Purpose
This file implements a Qualcomm Trace NoC CoreSight link/merger driver. It enables output ATB traffic from a trace network-on-chip component, assigns or reports a trace ID when available, and supports both AMBA and platform-device probing.

## Important APIs/Data Structures
The central state is `struct trace_noc_drvdata`, containing MMIO base, parent device, CoreSight device, APB clock, spinlock, and ATID. Hardware control uses `TRACE_NOC_CTRL`, `TRACE_NOC_XLD`, `TRACE_NOC_FREQVAL`, and `TRACE_NOC_SYNCR` register offsets. CoreSight callbacks are `trace_noc_enable()`, `trace_noc_disable()`, and `trace_noc_id()`, wired through `trace_noc_cs_ops`.

## Control Flow
Probe funnels through `_tnoc_probe()`, which allocates a CoreSight name, fetches platform data, maps MMIO, enables clocks, initializes the spinlock, allocates a system trace ID for AMBA devices, and registers a CoreSight link with trace ID sysfs attributes. Enable takes the spinlock, programs hardware only on the first reference, writes ATID and sync interval when supported, configures packet type bits, and sets port enable. Disable decrements the CoreSight reference count and clears control when the last user disables the link.

## Dependencies
The driver depends on AMBA and platform bus APIs, CoreSight platform data and registration, runtime PM for platform instances, APB clocks, MMIO helpers, device tree matching for `qcom,coresight-itnoc`, and the shared trace ID allocator for AMBA instances.

## Integration Points
It registers as a CoreSight `CORESIGHT_DEV_TYPE_LINK` with merger subtype and provides a `.trace_id` callback. It exposes a `traceid` sysfs attribute only when a valid ATID exists. AMBA IDs match Trace NoC components, while platform probing supports ITNoC nodes and runtime PM clock gating.

## Risks
Trace ID release is asymmetric: AMBA remove releases the allocated ATID, while platform mode uses `-EOPNOTSUPP` and hides the traceid attribute. Enable/disable relies on `csdev->refcnt` under a local spinlock; incorrect reference transitions would leave ATB traffic enabled or disabled early. The platform remove path uses `platform_get_drvdata()` while probe sets driver data through `dev_set_drvdata()`, which is equivalent for platform devices but worth preserving if refactored.

## Test/Build Signals
Build signals include successful compilation with CoreSight, AMBA, OF, and platform driver support. Runtime signals include device registration as `traceNoc*`, visible `traceid` only for ATID-capable devices, correct first-enable/last-disable register programming, runtime PM clock suspend/resume on platform devices, and clean trace ID release on AMBA removal.
