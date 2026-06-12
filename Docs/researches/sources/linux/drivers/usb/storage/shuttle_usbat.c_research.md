# Research: sources/linux/drivers/usb/storage/shuttle_usbat.c

## Purpose
`shuttle_usbat.c` implements usb-storage support for SCM/Shuttle USBAT bridges, including HP 8200e USB-ATAPI CD writers and USBAT02 CompactFlash-style storage. It provides bridge register access, user I/O control, device initialization, and two transport paths: ATAPI packet transport for the HP drive and disk-like flash transport for flash readers.

## Important APIs/Data Structures
- USBAT command, register, feature, and user-I/O constants define the bridge protocol.
- `struct usbat_info` in `us->extra` stores detected device type, sector count/size, sense fields, and media state for flash devices.
- Low-level helpers include `usbat_read()`, `usbat_write()`, `usbat_bulk_read()`, `usbat_bulk_write()`, `usbat_execute_command()`, `usbat_get_status()`, and `usbat_check_status()`.
- Block helpers such as `usbat_read_block()`, `usbat_write_block()`, `usbat_multiple_write()`, `usbat_read_blocks()`, and `usbat_write_blocks()` move data through the bridge.
- `usbat_hp8200e_transport()` handles ATAPI packet commands; `usbat_flash_transport()` handles synthetic disk commands for flash media.

## Control Flow
- `usbat_probe()` installs a placeholder Shuttle USBAT transport, Control/Bulk reset, and max LUN 0, then lets the unusual-device init function choose the real behavior.
- `init_usbat()` allocates `struct usbat_info`, toggles user I/O lines, waits for hardware readiness, tests bridge registers, enables card detect, detects the attached device type, selects the transport, and configures Shuttle features.
- For HP 8200e devices, `usbat_hp8200e_transport()` writes ATA PACKET setup registers, sends the 12-byte packet command, and then performs read/write data stages, including special `READ_10`/CD-read handling and long blanking timeouts.
- For flash devices, `usbat_flash_transport()` fakes `INQUIRY`, computes capacity, checks media, and dispatches `READ_10`/`READ_12`/`WRITE_10`/`WRITE_12` through flash data helpers.
- `REQUEST_SENSE`, `TEST_UNIT_READY`, and `ALLOW_MEDIUM_REMOVAL` are handled locally in the flash path.

## Dependencies
- Uses usb-storage Control/Bulk reset and probe/lifecycle helpers.
- Uses SCSI command definitions, scatter-gather accessors, and transfer-buffer helpers.
- Uses USB bulk/control transfers and bridge-specific command wrappers.
- Uses timing delays during initialization and long-running optical-media commands.

## Integration Points
- Device-specific unusual entries select either `init_usbat_cd()` or `init_usbat_flash()`, both of which call `init_usbat()` with a target device type.
- The module can present either an optical ATAPI device or a disk-like flash reader under the same bridge family.
- The transport selection is stored in `us->transport`, making the usb-storage core unaware of the bridge-specific split after initialization.

## Risks
- Initialization is timing-sensitive and depends on multiple fixed sleeps and register tests.
- The HP 8200e path uses device-specific ATA PACKET setup and special cases optical commands; incorrect lengths or timeouts can hang or fail commands.
- Flash capacity and media state are inferred through bridge commands and can become stale across media changes.
- A file-scope `transferred` counter is shared state and assumes serialized command handling.

## Test/Build Signals
- Build signals include successful expansion of `unusual_usbat.h` and compatibility with usb-storage CB reset APIs.
- Runtime debug output traces initialization stages, status bytes, register tests, transport selection, capacity, and read/write operations.
- Tests should cover both CD and flash initialization, user-I/O/card-detect behavior, inquiry/capacity emulation, flash read/write, HP packet reads/writes, optical blank timeout path, media change, and reset recovery.
