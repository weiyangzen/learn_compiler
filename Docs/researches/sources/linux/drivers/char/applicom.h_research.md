# Research: sources/linux/drivers/char/applicom.h

## Purpose
`applicom.h` defines the shared memory layout and register offsets used by the Applicom Profibus card driver. It is the wire-format contract between the kernel driver and board RAM/doorbell registers.

## Important APIs and Data Structures
- The macro block names fixed offsets into the board's shared RAM region, such as `DATA_TO_PC_READY`, `RAM_TO_PC`, `RAM_FROM_PC`, `TYPE_CARD`, and `SERIAL_NUMBER`.
- `struct mailbox` describes the main 256-byte payload plus metadata that the host exchanges with the board.
- `struct st_ram_io` models the small control/status area in shared memory, including ready flags, ticket/card routing, ack fields, error bytes, and version/card count fields.

## Control Flow
- The header has no executable control flow, but its offsets directly drive all read/write, interrupt, and ioctl logic in `applicom.c`.

## Dependencies
- It depends only on fixed-width integer types and consumers that understand the board layout.
- `applicom.c` is the intended consumer and assumes these structures map exactly onto the device protocol.

## Integration Points
- The write path in `applicom.c` copies a userspace `struct st_ram_io` plus `struct mailbox` into board RAM using these offsets.
- The read and ioctl paths interpret status, error, version, board type, and serial number by reading the same layout.

## Risks
- Structure layout must remain compatible with the hardware protocol; field reordering or padding changes would be catastrophic.
- Several constants are raw offsets with little semantic checking, so accidental misuse in the C file would compile cleanly but corrupt board communication.
- The driver intentionally uses byte-at-a-time I/O, implying the hardware is sensitive to access width and alignment.

## Test/Build Signals
- Build-time signal is simply that `applicom.c` compiles against these declarations.
- Runtime signals are indirect: successful board signature checks, readable version/type/serial fields, and correct mailbox exchange depend on these definitions being accurate.
