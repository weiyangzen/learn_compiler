# Research: sources/linux/drivers/usb/class/cdc-acm.h

## Purpose
This header defines private constants, buffer structures, the main `struct acm`, and quirk flags used by the CDC ACM TTY driver in `cdc-acm.c`.

## Important APIs/Data Structures
- `ACM_TTY_MAJOR`, `ACM_TTY_MINORS`, and `ACM_MINOR_INVALID` define the TTY major and minor space.
- `USB_RT_ACM` defines the class/interface request type used for ACM control transfers.
- `ACM_NW` and `ACM_NR` define the number of write and read buffers.
- `struct acm_wb` stores one write buffer, DMA handle, URB, length, owning ACM instance, and in-use flag.
- `struct acm_rb` stores one read buffer, DMA handle, index, and owning ACM instance.
- `struct acm` stores device/interface pointers, TTY port, control/read/write URBs and buffers, CDC line coding, modem-control state, locks, work item, wait queue, buffer sizes, minor number, PM state, interface layout flags, delayed-write anchor, and quirk flags.
- Quirk flags include `NO_UNION_NORMAL`, `SINGLE_RX_URB`, `NO_CAP_LINE`, `IGNORE_DEVICE`, `QUIRK_CONTROL_LINE_STATE`, `CLEAR_HALT_CONDITIONS`, `SEND_ZERO_PACKET`, `DISABLE_ECHO`, `MISSING_CAP_BRK`, and `NO_UNION_12`.

## Control Flow
There is no executable control flow in this header. `cdc-acm.c` allocates `struct acm`, fills read/write buffer arrays during probe, toggles event bits in IRQ/work/TTY paths, and interprets quirk flags from the USB ID table.

## Dependencies
- Depends on USB, TTY, CDC, URB, DMA, workqueue, waitqueue, and synchronization types included by `cdc-acm.c`.
- The header is tightly coupled to `cdc-acm.c`; it is not a public USB CDC API.

## Integration Points
- Defines the state object that connects USB interface data, TTY driver data, URB contexts, and tty-port lifetime management.
- Quirk bits are populated from `acm_ids[]` and alter probe, control-line, read-URB, zero-packet, and echo behavior.
- Event flag indexes are used by interrupt callbacks and deferred work to coordinate TTY wakeups and RX recovery.

## Risks
- `ACM_NW` and `ACM_NR` must remain powers of two per the line-discipline buffering assumption documented in the file.
- `struct acm` fields are shared across IRQ callbacks, workqueues, TTY calls, PM, and disconnect; locking discipline in `cdc-acm.c` depends on this layout.
- Adding quirk bits requires keeping the bit namespace synchronized with existing ID table uses.

## Test/Build Signals
- Build validation is indirect through `CONFIG_USB_ACM`.
- Runtime signals include stable read/write buffering under line-discipline small writes, correct event-bit handling, and correct behavior for each quirk flag represented in the USB ID table.
