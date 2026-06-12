# Research: sources/linux/drivers/macintosh/macio-adb.c

## Purpose
`macio-adb.c` implements an ADB controller driver for the Mac I/O Hydra-style `chrp,adb0` controller. It plugs into the unified ADB layer as `macio_adb_driver`.

## Important APIs/Data Structures
- `struct adb_regs` models the controller's padded MMIO registers.
- `macio_adb_driver` provides `.probe`, `.init`, `.send_request`, `.autopoll`, `.poll`, and `.reset_bus`.
- `current_req`/`last_req` form the queued ADB request list.
- Register bits such as `DFB`, `TAG`, `TAR`, `DTB`, `CRE`, and `ADB_RST` drive the hardware protocol.

## Control Flow
Probe checks for an OF node compatible with `chrp,adb0`. Init maps its resource, clears controller state, enables all active devices and autopolling, maps/requests the IRQ, and enables data/tag interrupts. Requests strip the leading `ADB_PACKET`, queue under `macio_lock`, and assert `TAR` to begin transfer. The interrupt handler writes request bytes on `TAG`, collects replies or autopoll data on `DFB`, completes requests outside the spinlock, and forwards unsolicited/autopoll packets to `adb_input()`.

## Dependencies
The file depends on OF address/IRQ parsing, PowerPC MMIO helpers, Linux ADB core, and Hydra/MacIO register semantics. It uses `request_irq()` and synchronous polling for early or sync callers.

## Integration Points
The exported object is the `struct adb_driver` instance consumed by unified ADB selection code. It also integrates with the input stack indirectly through `adb_input()`.

## Risks
The reset path busy-waits under IRQ-disabled spinlock for up to a large timeout. Error bits other than successful reply mostly suppress data without detailed error propagation. There is no remove path for unmapping/freeing IRQ after init, matching static platform hardware assumptions.

## Test/Build Signals
Build requires ADB and PowerMac/MacIO definitions. Runtime signals include detection of `chrp,adb0`, successful IRQ request, boot log `adb: mac-io driver 1.0 for unified ADB`, functional ADB keyboard/mouse, autopoll delivery, and reset-bus completion.
