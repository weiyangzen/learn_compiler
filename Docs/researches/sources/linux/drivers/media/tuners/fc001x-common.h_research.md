# Research: sources/linux/drivers/media/tuners/fc001x-common.h

## Purpose
Defines shared FC001x tuner constants used by FC0012 and FC0013 drivers.

## Important APIs/Data Structures
`enum fc001x_xtal_freq` identifies supported crystal clocks: 27 MHz, 28.8 MHz, and 36 MHz. `enum fc001x_fe_callback_commands` defines `FC_FE_CALLBACK_VHF_ENABLE` for frontend callbacks that switch VHF/UHF paths.

## Control Flow
The header has no executable flow. Tuner attach/config paths store these enum values, and tuning logic branches on them when calculating PLL values or invoking callbacks.

## Dependencies
No external includes are needed in this file. Users provide DVB/frontend context.

## Integration Points
Included by `fc0012.h` and `fc0013.h`, making the crystal and callback constants part of their public interfaces.

## Risks
Changing enum values can break callers that store or compare raw values. Adding a crystal option requires updates to both FC0012 and FC0013 PLL math.

## Test/Build Signals
Build signals include FC0012/FC0013 compiling with shared enum names. Runtime signals include correct tuning across boards with each supported crystal and correct VHF path switching when callbacks are implemented.
