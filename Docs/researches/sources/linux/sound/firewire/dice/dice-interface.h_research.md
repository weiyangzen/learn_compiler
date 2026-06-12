# Research: sources/linux/sound/firewire/dice/dice-interface.h

## Purpose
This header documents the DICE device register interface, including private address space layout, global control/status registers, TX/RX stream registers, and extended sync registers.

## Important APIs/Data Structures
It defines `DICE_PRIVATE_SPACE`, section offset/size registers, `GLOBAL_OWNER`, notification bits, nickname and clock registers, clock capability bits, stream count/size/channel/MIDI/speed/name registers, AC3 capability registers, and extended sync fields.

## Control Flow
Drivers read section offsets, derive sub-addresses, claim `GLOBAL_OWNER`, receive notifications, configure `GLOBAL_CLOCK_SELECT`, write TX/RX isochronous channels, set `GLOBAL_ENABLE`, and read status/format registers.

## Dependencies
The header is self-contained macro definitions consumed by DICE transaction, stream, proc, and format-detection code.

## Integration Points
`dice-transaction.c` uses global owner/notification and section offsets. `dice-stream.c` reads/writes TX/RX stream registers. `dice-proc.c` formats most of these registers for diagnostics.

## Risks
All values are big-endian, but strings are also byte-swapped by firmware and require fixup. Register availability depends on section sizes and firmware version; callers must guard older firmware.

## Test/Build Signals
Runtime validation comes from successful sub-address discovery, correct clock capability reads, stream channel programming, and proc output that decodes global/TX/RX/extended-sync sections.
