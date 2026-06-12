# Research: sources/linux/include/linux/can/platform/flexcan.h

## Purpose
Defines minimal platform data for FlexCAN devices that cannot fully rely on firmware discovery.

## Important APIs/Data Structures
`struct flexcan_platform_data` carries `clock_frequency` and `clk_src`.

## Control Flow
There is no control flow. The FlexCAN driver reads the platform data during probe.

## Dependencies
Uses fixed-width integer types from the including kernel context.

## Integration Points
Used by platform board files or glue code for FlexCAN CAN controller registration.

## Risks
Incorrect clock frequency or source selection breaks bitrate programming and bus operation.

## Test/Build Signals
Runtime signals are successful FlexCAN probe, clock setup, bitrate configuration, and CAN traffic on the bus.
