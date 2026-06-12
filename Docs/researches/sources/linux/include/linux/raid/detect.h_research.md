# Research: sources/linux/include/linux/raid/detect.h

## Purpose
This small header declares early MD RAID autodetection hooks used during boot and block-device setup.

## Important APIs/data structures
`md_autodetect_dev(dev_t dev)` records or probes a device for MD autodetection. `md_run_setup()` is declared when `CONFIG_BLK_DEV_MD` is enabled and otherwise becomes an inline no-op.

## Control flow
Boot or device-discovery code can call `md_autodetect_dev()` as candidate devices appear. Later setup code calls `md_run_setup()` to assemble detected MD arrays when MD support is built in. Without MD support, the setup call compiles away.

## Dependencies
The header assumes `dev_t` is visible to consumers and depends on the `CONFIG_BLK_DEV_MD` build option for setup behavior.

## Integration points
It integrates block-device discovery with the MD RAID subsystem. The no-op fallback lets generic boot code call `md_run_setup()` without conditional compilation around every call site.

## Risks
The no-op fallback can hide missing RAID assembly in kernels built without MD support. `md_autodetect_dev()` remains declared unconditionally, so consumers still require a definition in configurations where they call it.

## Test/build signals
Build signals include successful boot/block setup with and without `CONFIG_BLK_DEV_MD`. Runtime signals include automatic MD array assembly from detected component devices in MD-enabled kernels and harmless setup calls in MD-disabled kernels.
