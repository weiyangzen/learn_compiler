# Research: sources/linux/tools/usb/usbip/src/utils.h

## Purpose

`utils.h` declares the shared usbip client utility function.

## Important APIs/Data Structures

The sole API is `modify_match_busid()`.

## Control Flow

Bind and unbind command implementations include the header and call the helper with an add/remove flag.

## Dependencies

It is otherwise standalone.

## Integration Points

It connects `utils.c` to the command sources that manipulate usbip-host matching.

## Risks

The integer add flag is not type-safe; callers must pass the intended boolean semantics.

## Test/Build Signals

Compilation of bind and unbind commands validates the declaration.
