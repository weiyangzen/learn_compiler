# Research: sources/linux/drivers/hwtracing/coresight/coresight-tpda.c

## Purpose
This file implements the Qualcomm Trace, Profiling and Diagnostics Aggregator (TPDA) as a CoreSight link/merger. TPDA packetizes and aggregates incoming TPDM data streams, configures per-port element sizes, and exposes sysfs controls for synchronization, flush, and cross-trigger behavior.

## Important APIs/Data Structures
The driver state is `struct tpda_drvdata` from `coresight-tpda.h`, containing MMIO base, CoreSight device, lock, ATID, discovered DSB/CMB element sizes, cross-trigger flags, channel mode, and sync settings. Core functions include `tpda_get_element_size()`, `tpda_enable_pre_port()`, `tpda_enable_port()`, `tpda_enable()`, `tpda_disable()`, and `tpda_trace_id()`. Sysfs attributes are built around `struct tpda_trig_sysfs_attribute`.

## Control Flow
During probe, the AMBA device is mapped, a system trace ID is allocated, CoreSight link metadata is registered, and TPDA sysfs groups are attached. On first port enable, `tpda_enable_pre_port()` programs global TPDA control and synchronization settings. Each port enable walks upstream CoreSight input connections to find exactly one TPDM for that port, reads `qcom,dsb-element-bits` and/or `qcom,cmb-element-bits`, programs the port control element-size fields, and enables the port. Disable clears the per-port enable bit when the input connection reference count reaches zero.

## Dependencies
TPDA depends on the CoreSight graph, AMBA, device tree/fwnode properties, the TPDM driver’s `struct tpdm_drvdata` and `coresight_device_is_tpdm()` helper, the shared trace ID allocator, MMIO helpers, and CoreSight lock/unlock macros.

## Integration Points
The driver registers a CoreSight link of merger subtype and exposes `.trace_id` so downstream sinks can identify TPDA-originated packets. It consumes TPDM dataset element-size properties through upstream graph traversal and honors CoreSight connection filters via `filter_src_fwnode` and `filter_src_dev`. Sysfs controls expose global and per-port flush requests, synchronization mode/count, timestamp/frequency trigger controls, and CMB channel mode.

## Risks
TPDA enablement is sensitive to graph topology: multiple TPDMs under one port return `-EEXIST`, missing element-size properties prevent port enable, and filtered connections must resolve correctly. Some sysfs reads require the device to be enabled and return `-EINVAL` otherwise, so user-space tooling must account for state. The driver stores pending control flags and applies them at enable time, so writes while active may not affect current hardware state unless explicitly written through flush paths.

## Test/Build Signals
Build signals include successful compilation with TPDM headers and CoreSight AMBA support. Runtime signals include TPDA registering as a link merger, unique ATID allocation and release, sysfs attributes under the TPDA device, successful enable only when upstream TPDM element-size properties exist, and expected warnings for multiple or missing TPDM sources.
