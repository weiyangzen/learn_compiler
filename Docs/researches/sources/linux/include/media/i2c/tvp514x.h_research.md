# Research: sources/linux/include/media/i2c/tvp514x.h

## Purpose
Defines TVP514x decoder module constants, analog input/output enums, frame dimensions, and interface polarity platform data.

## Important APIs/Data Structures
- TVP514X_MODULE_NAME and TVP514X_XCLK_BT656 identify driver name and BT.656 clock.
- NTSC/PAL active pixel/line constants define standard sizes.
- enum tvp514x_input enumerates CVBS and S-Video pin combinations.
- enum tvp514x_output selects 10/20-bit 4:2:2 output with embedded or separate sync.
- struct tvp514x_platform_data configures clock, HSYNC, and VSYNC polarity.

## Control Flow
Routing selects a CVBS/S-Video input and output bus format; platform polarity settings tell the decoder how to drive the host interface.

## Dependencies
- Uses bool from kernel context.

## Integration Points
- Used by TI TVP514x V4L2 decoder subdevice and host capture bridge.

## Risks
- Input enum values encode register mux fields, not sequential abstract IDs.
- The spelling OUTPUT_20BIT_422_SEPERATE_SYNC is part of the public header and should not be changed casually.
- Polarity mismatch causes capture sync failures.

## Test/Build Signals
Compile the TVP514x driver and test NTSC/PAL capture, each wired input, and each supported output sync mode.
