# Research: sources/linux/include/linux/usb/isp116x.h

## Purpose
Declares platform data for Philips/NXP ISP116x USB host-controller glue.

## Important APIs/Data Structures
`struct isp116x_platform_data` describes board-specific controller settings such as register access width/endian behavior, remote wakeup behavior, over-current handling, power switching, and delay/configuration hooks used by the platform driver.

## Control Flow
Board or platform setup code passes the platform data to the ISP116x driver. During probe and power transitions the driver reads these flags/callbacks to configure bus access and port power behavior.

## Dependencies
Depends on platform-device style board data and the ISP116x HCD driver consuming the structure.

## Integration Points
Integrates non-discoverable ISP116x host-controller hardware with Linux USB HCD registration and platform power wiring.

## Risks
Incorrect bus width, endian, or power polarity settings can make register access fail or damage port-power behavior. Platform callbacks must be valid for the controller’s lifecycle and suspend/resume contexts.

## Test/Build Signals
Build signal is the ISP116x platform driver compiling with the structure. Runtime signals include successful register access, root-hub enumeration, over-current handling, and suspend/resume on boards using this platform data.
