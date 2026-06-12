# Research: sources/linux/include/linux/leds-lp3944.h

## Purpose
`leds-lp3944.h` defines platform data for the LP3944 eight-channel LED controller.

## Important APIs/Data Structures
Constants name channels `LP3944_LED0` through `LP3944_LED7` and set `LP3944_LEDS_MAX` to 8. `enum lp3944_status` encodes off, on, DIM0, and DIM1 hardware states. `enum lp3944_type` distinguishes absent, normal LED, and inverted LED channels. `struct lp3944_led` names one channel and its type/status. `struct lp3944_platform_data` supplies an array of channel descriptors and a populated count.

## Control Flow
There are no functions. Platform code describes channel names and default states; the LP3944 driver uses that array at probe to register LED class devices and initialize hardware state.

## Dependencies
The header assumes `u8` is available from include context and otherwise has no explicit dependencies.

## Integration Points
Legacy board files or platform-data users for the LP3944 driver include this header to configure channel layout.

## Risks
`leds_size` must not exceed `LP3944_LEDS_MAX`. The driver must honor inverted channel semantics. Missing masks on status values could matter if platform data is invalid.

## Test/Build Signals
Build with LP3944 platform users. Runtime signals include probe, per-channel LED registration, initial status programming, inverted LED behavior, and dimmer state changes.
