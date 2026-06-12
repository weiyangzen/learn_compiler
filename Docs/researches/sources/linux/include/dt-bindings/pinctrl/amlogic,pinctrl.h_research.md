# Research: sources/linux/include/dt-bindings/pinctrl/amlogic,pinctrl.h

## Purpose
Defines generic Amlogic pin bank IDs and a packed pinmux helper.

## Important APIs/Data Structures
The file enumerates normal GPIO banks A through Z, special banks DV, AO, CC, TEST_N, and ANALOG, and provides `AML_PINMUX(bank, offset, mode)` to pack bank, pin offset, and function mode into one cell.

## Control Flow
DTS pinctrl entries call `AML_PINMUX`; Amlogic pinctrl drivers unpack the value into bank, offset, and mode fields before programming mux registers.

## Dependencies
Self-contained; values define an Amlogic bank-numbering and packed-cell ABI.

## Integration Points
Integrated by Amlogic SoC pinctrl node descriptions and peripheral pin states.

## Risks
The packed format allocates 8-bit fields for bank/offset/mode. Supplying an out-of-range value can truncate or collide with another pinmux value.

## Test/Build Signals
Signals include successful DT preprocessing, pinctrl state application, and correct muxing across normal and always-on/special GPIO banks.
