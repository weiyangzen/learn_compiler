# Research: sources/linux/drivers/input/misc/yealink.h

## Purpose
Protocol and LCD-map header for the Yealink P1K USB phone driver. It defines the control packet ABI, command IDs, LCD line sizes, and macro-expanded segment/icon map used by `yealink.c`.

## Important APIs/Data Structures
`struct yld_ctl_packet` is the packed 16-byte USB control payload: command, size, big-endian offset, 11 data bytes, and checksum. Command macros include initialization, key polling/scancode, LCD update, LED, ringtone volume/notes, ringtone on/off, and dialtone. When `_SEG` and `_PIC` are defined, the file emits `lcdMap[]` entries and LCD line offsets/sizes.

## Control Flow
The normal include path defines packet layout and command constants. The second include path is conditional: `yealink.c` defines `_SEG` and `_PIC`, includes this header inside a static array initializer, and receives a table mapping logical LCD positions and pictograms to bytes/bits in `struct yld_status`.

## Dependencies
Depends on Linux integer types and `offsetof(struct yld_status, ...)` being valid for the macro-expanded section. The map requires caller-provided `_SEG` and `_PIC` macros.

## Integration Points
`yealink.c` uses the command constants for USB control transfers and the LCD constants for sysfs line slicing. The line/icon map is the authoritative display geometry for sysfs-visible text and icons.

## Risks
The header intentionally has content after the include guard for macro expansion; refactoring it like a normal guarded header would break `lcdMap`. Packet fields are protocol-sized and packed, so alignment or endian changes would break USB communication.

## Test/Build Signals
Build signal is successful dual-use inclusion by `yealink.c`. Runtime validation is correct LCD segment mapping, icon names, packet length matching endpoint payload, and valid checksums for every command.
