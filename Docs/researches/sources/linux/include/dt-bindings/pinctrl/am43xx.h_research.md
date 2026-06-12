# Research: sources/linux/include/dt-bindings/pinctrl/am43xx.h

## Purpose
Defines AM43xx pinctrl mux modes, electrical flags, deep-sleep/off-state flags, and an address-to-pad helper.

## Important APIs/Data Structures
The API includes mux modes 0-9, pull/input/slew bits, DS0 low-power state composition macros, active `PIN_*` macros, wakeup enable, and `AM4372_IOPAD(pa, val)` for deriving pad offsets from physical addresses.

## Control Flow
DTS pinctrl tables use the mux/electrical macros and may use `AM4372_IOPAD` to emit offset/value cells. The AM43xx pinctrl driver programs padconf registers from those cells.

## Dependencies
Self-contained; values are AM43xx padconf bit encodings.

## Integration Points
Integrated by AM437x board DTS pin states for active and low-power configurations.

## Risks
`AM4372_IOPAD(pa, val)` expands as adjacent DTS cells, so syntax misuse can be subtle. DS0 flags are separate low-power-state controls and should not be confused with active pin flags.

## Test/Build Signals
Signals include dtc preprocessing, pinctrl state selection during probe/suspend, wakeup behavior, and peripheral I/O working with the intended pull and drive state.
