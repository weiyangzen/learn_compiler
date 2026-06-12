# Research: sources/linux/drivers/macintosh/via-macii.c

## Purpose
`via-macii.c` implements the Mac II-class VIA ADB transport for many m68k Macintosh systems. It drives the ADB transceiver directly through VIA shift-register and state pins.

## Important APIs/Data Structures
- `via_macii_driver` is the unified ADB driver instance.
- `macii_state` tracks `idle`, `sending`, and `reading`.
- `current_req`/`last_req` queue requests; `reply_buf` stores autopoll replies.
- `autopoll_devs`, `last_cmd`, `last_talk_cmd`, and `last_poll_cmd` manage software autopolling and SRQ handling.

## Control Flow
Probe checks `macintosh_config->adb_type == MAC_ADB_II` and selects `via1`. Init configures VIA port directions/state, shift register input mode, and requests the ADB IRQ. Requests are appended to the queue and started immediately if idle. The interrupt handler toggles VIA ADB state bits for command/data phases, handles bus timeout and SRQ conditions, stores direct replies or autopoll replies, calls completion callbacks, forwards autopoll data to `adb_input()`, and queues the next poll/request when returning to idle.

## Dependencies
This file depends on m68k Macintosh machine configuration, VIA register layout, Mac interrupt numbers, and the Linux ADB core. It does not use OF or MacIO.

## Integration Points
The integration point is the unified ADB driver table. Keyboard/mouse packets flow into the common ADB layer through `adb_input()`, and ADB bus reset/autopoll requests come from that layer.

## Risks
The implementation is a timing/state-machine driver with limited hardware buffering. Software autopoll only polls devices in the known autopoll bitmap, so newly attached unprobed devices asserting SRQ may not be serviced. It relies on local IRQ disabling rather than a spinlock because it targets classic m68k VIA operation.

## Test/Build Signals
Build requires m68k Macintosh ADB support. Runtime validation includes probe log `adb: Mac II ADB Driver v1.0 for Unified ADB`, working keyboard/mouse, successful bus reset, and stable autopoll/SRQ handling without stuck state bits.
