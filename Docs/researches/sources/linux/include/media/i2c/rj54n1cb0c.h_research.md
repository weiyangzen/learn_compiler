# Research: sources/linux/include/media/i2c/rj54n1cb0c.h

## Purpose
Defines private platform data for the RJ54N1CB0C image sensor.

## Important APIs/Data Structures
- struct rj54n1_pdata contains master-clock frequency and ioctl_high flag.

## Control Flow
The driver uses mclk_freq for timing and ioctl_high to select board-specific control-line behavior.

## Dependencies
- No direct includes; uses unsigned int and bool.

## Integration Points
- Used by board code instantiating the RJ54N1CB0C sensor subdevice.

## Risks
- mclk_freq must match hardware or all timing calculations are suspect.
- ioctl_high is board-specific and ambiguous without matching driver behavior.

## Test/Build Signals
Build the sensor driver and verify probe/timing plus the GPIO/control polarity represented by ioctl_high.
