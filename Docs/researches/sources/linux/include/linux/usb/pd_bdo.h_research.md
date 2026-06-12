# Research: sources/linux/include/linux/usb/pd_bdo.h

## Purpose
Defines USB PD BIST Data Object mode constants.

## Important APIs/Data Structures
BDO mode macros encode receive, transmit, counters, carrier modes 0-3, eye pattern, and test data in the high nibble. `BDO_MODE_MASK(mode)` isolates the mode bits.

## Control Flow
PD compliance or policy code places one of these mode values into a BIST data object or masks a received object to determine requested BIST behavior.

## Dependencies
Depends only on fixed-width integer semantics from consumers.

## Integration Points
Used by TCPM/PD stacks and TCPC drivers during USB PD BIST compliance testing.

## Risks
BIST modes can place hardware into test signaling states; policy must exit or reset correctly. The mode occupies high bits, so combining with other BDO fields must preserve the mask.

## Test/Build Signals
Signals include BIST mode parsing, TCPC transmit/receive BIST commands, and USB PD compliance tests for carrier, eye, and test-data modes.
