# Research: sources/linux/include/uapi/linux/cyclades.h

## Purpose
This legacy header preserves ioctl numbers and a monitor structure for Cyclades serial features whose kernel support has been removed.

## Important APIs/Data Structures
`struct cyclades_monitor` contains interrupt and character counters. Constants define historical ioctl numbers such as `CYGETMON`, threshold get/set, timeout get/set, receive flow control, RTS/DTR inversion, polling cycle, CD1400 version, and wait settings. The file emits preprocessor warnings that support has been removed.

## Control Flow
There is no supported runtime flow in current kernels. Legacy userspace may still compile against the constants, but the corresponding device support is no longer present.

## Dependencies
The header is standalone.

## Integration Points
It integrates only with legacy Cyclades serial userspace sources or compatibility builds that still include this header.

## Risks
The explicit `#warning` lines can break builds that treat warnings as errors. Runtime use of the ioctl numbers should not be assumed to work on current kernels.

## Test/Build Signals
Build signals include visible compiler warnings on inclusion. Runtime signals, where legacy support existed, would have included monitor/threshold/timeout ioctl responses; on current kernels the expected signal is absence of functional driver support.
