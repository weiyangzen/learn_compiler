# Research: sources/linux/drivers/video/fbdev/via/via_aux_vt1632.c

## Purpose
This file detects VIA VT1632 DVI transmitter devices across possible I2C addresses.

## Important APIs/Data Structures
It defines private `probe()` and public `via_aux_vt1632_probe()`. Detection uses the four-byte ID `{0x06, 0x11, 0x92, 0x31}` and registers a `struct via_aux_drv` named `"VT1632 DVI Transmitter"`.

## Control Flow
The public probe iterates addresses `0x08` through `0x0F`. Each address is read from register `0x00`; exact ID match logs address-specific discovery and appends the aux driver.

## Dependencies
It depends on `via_aux.h`, I2C transfer support, and `memcmp()`.

## Integration Points
`via_aux.c` invokes this early in the aux probe sequence. DVI support elsewhere uses TMDS chip state, so this generic discovery list is a detection aid rather than the sole DVI control mechanism.

## Risks
Wide address scanning may interact with other devices on unusual buses. No cleanup/configuration callback is provided.

## Test/Build Signals
Build validates declaration/definition consistency. Hardware tests should verify detection at the actual strapped address and no false positives across the scanned range.
