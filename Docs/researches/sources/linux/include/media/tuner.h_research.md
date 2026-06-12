# Research: sources/linux/include/media/tuner.h

## Purpose
Defines legacy tuner model IDs, TDA9887 option flags, tuner operating modes, and tuner setup structure for V4L2 bridge-to-tuner configuration.

## Important APIs/Data Structures
- TUNER_* macros assign numeric identifiers to known tuner modules/chips.
- TDA9887_* flags configure IF-PLL behavior, ports, de-emphasis, automute, gating, gain, radio IF, and TOP.
- enum tuner_mode defines radio and analog-TV mode masks.
- struct tuner_setup carries I2C address, tuner type, allowed mode mask, optional config pointer, and bridge callback.

## Control Flow
Bridge drivers broadcast tuner setup commands with address/type/mode constraints; tuner-core accepts commands relevant to its mode and may call back into the bridge for reset/GPIO style actions.

## Dependencies
- Only active under __KERNEL__.
- linux/videodev2.h and media/v4l2-mc.h.

## Integration Points
- Pairs with tuner-types.h database and V4L2 subdev command paths in legacy analog TV/radio devices.

## Risks
- Numeric TUNER_* IDs are a long-lived contract and should not be renumbered.
- ADDR_UNSET is 255, distinct from valid 7-bit I2C addresses.
- mode_mask must be set carefully on boards with separate radio and TV tuners.
- tuner_callback crosses driver ownership boundaries.

## Test/Build Signals
Build tuner-core users and test setup broadcasts, address filtering, radio/TV mode switching, TDA9887 flags, and bridge callback paths.
