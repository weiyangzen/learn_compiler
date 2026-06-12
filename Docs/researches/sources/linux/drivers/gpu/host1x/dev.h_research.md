# Research: sources/linux/drivers/gpu/host1x/dev.h

## Purpose
Defines the central host1x device object, SoC capability descriptor, operation-table interfaces, and inline hardware dispatch helpers.

## Important APIs/data structures
`struct host1x_info`, `struct host1x`, operation tables for channel/CDMA/pushbuffer/debug/syncpoint/interrupt handling, SID/table descriptors, MMIO accessors, and inline wrappers such as `host1x_hw_channel_submit()` and `host1x_hw_syncpt_load()`.

## Control flow
Per-generation init files assign operation-table pointers into `struct host1x`. Generic code then calls inline wrappers, keeping hardware conditionals isolated to `hw/*.c` instantiations.

## Dependencies
Includes device, IOMMU, IOVA, IRQ, platform, reset, and host1x subsystem headers for CDMA/channel/context/intr/job/syncpt.

## Integration points
Almost every listed file includes or depends on this header, making it the contract between generic host1x orchestration and generation-specific register programming.

## Risks
Missing or mismatched operation-table assignments cause NULL callbacks at runtime. Capability fields such as `has_wide_gather`, `has_hypervisor`, and table counts must match hardware registers.

## Test/build signals
Compile-time signal is broad inclusion across the driver. Runtime signal is successful per-SoC init and stable behavior through all wrapper calls.
