# Research: sources/linux/sound/usb/usx2y/usx2y.h

## Purpose
This common header defines legacy US-X2Y driver versioning, hwdep ID strings, supported hardware type IDs, USB product IDs, and chip status flags.

## Important APIs/Data Structures
It defines `USX2Y_DRIVER_VERSION`, `SND_USX2Y_LOADER_ID`, `SND_USX2Y_USBPCM_ID`, hardware type enum values for US-122/US-224/US-428, product IDs, and chip-status bits `USX2Y_STAT_CHIP_INIT`, `USX2Y_STAT_CHIP_MMAP_PCM_URBS`, and `USX2Y_STAT_CHIP_HUP`.

## Control Flow
The header has no runtime flow. Its flags drive runtime decisions: hwdep status reports readiness, PCM open paths select standard versus mmap transport, mmap rejects uninitialized devices, and disconnect marks hangup.

## Dependencies
It is self-contained apart from normal C preprocessing and is included by legacy US-X2Y source files.

## Integration Points
`usbusx2y.c` uses product IDs and hangup status. `usX2Yhwdep.c` uses loader IDs, hardware type IDs, version, and init status. `usx2yhwdeppcm.c` uses the USBPCM ID and mmap transport status bit.

## Risks
These values are part of user-visible behavior through hwdep IDs, module descriptions, and supported USB device matching. Changing product IDs or status-bit meanings would break probe and userspace integration.

## Test/Build Signals
Compile-time use across the legacy driver validates symbol availability. Runtime signals include correct hwdep names, supported product matching, firmware readiness reporting, and standard/mmap PCM mutual exclusion.
