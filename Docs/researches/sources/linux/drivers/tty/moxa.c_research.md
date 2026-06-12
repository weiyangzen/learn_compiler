# Research: sources/linux/drivers/tty/moxa.c

## Purpose

`moxa.c` implements the MOXA Intellio family PCI multiport tty driver. It loads board firmware, maps board shared memory, registers up to four boards with up to 32 ports each, polls firmware-maintained interrupt/status tables, and exposes each port through the Linux tty core as `ttyMX*`.

## Important APIs/Data Structures

- Large register and firmware constants describe C218, CP204J, and C320 board configuration areas, firmware commands, per-port external tables, ring-buffer layout, flow-control bits, and data-mode encodings.
- `moxa_boards[MAX_BOARDS]` stores board type, port count, readiness, per-port array, mapped base memory, and interrupt table pointers.
- `struct moxa_port` contains a `tty_port`, owning board, per-port firmware table address, UART type, cached cflag, status flags, DCD state, line-control state, and low-water tracking.
- `moxa_ops` provides tty operations for open/close/write/flush/modem control/termios/start/stop/hangup/break/serial info.
- `moxa_port_ops` provides tty-port carrier, DTR/RTS, and shutdown callbacks.
- Firmware-facing helpers include `moxafunc()`, `moxafuncret()`, `moxa_load_fw()`, `MoxaPortEnable()`, `MoxaPortSetTermio()`, `MoxaPortWriteData()`, and `MoxaPortReadData()`.

## Control Flow

Module init allocates a dynamic raw tty driver, registers it, and then registers the PCI driver. PCI probe enables the device, finds a free board slot, requests and maps BAR 2, sets board type/port count, and calls `moxa_init_board()`. Board initialization allocates all port structures, initializes tty ports and defaults, requests the firmware file matching the board type, loads firmware into the mapped board memory, marks the board ready under `moxa_lock`, starts the polling timer if needed, and registers tty devices for active ports.

Opening a tty validates board readiness and port range under `moxa_openlock`, increments the port count, sets tty linkage, initializes hardware on first open, configures termios/line control/FIFO, enables the port, then blocks until ready according to tty-port semantics. Closing stores the latest cflag and delegates to `tty_port_close()`.

Writes call `MoxaPortWriteData()` under the global spinlock. That function computes firmware TX ring free space, switches dynamic memory pages as needed, copies bytes into board memory, advances the TX write pointer, and kicks firmware transmit IRQ state. Polling via `moxa_poll()` scans ready boards, reads the firmware interrupt table when pending, calls `moxa_poll_port()` for each port, wakes writers when queues drain below thresholds, drains RX rings into tty flip buffers, handles BREAK and DCD line changes, acknowledges port and board interrupt state, and reschedules itself while boards are active.

Termios changes map Linux cflags and iflags into MOXA firmware data mode, baud, XON/XOFF, FIFO, and hardware/software flow-control commands. Board removal clears readiness, hangs up active ttys, waits for initialized ports to close, unregisters tty devices, unmaps memory, and frees port storage.

## Dependencies

- Linux PCI core, firmware loader, tty core, tty ports, timers, spinlocks, mutexes, and MMIO helpers.
- External firmware files declared with `MODULE_FIRMWARE`: `c218tunx.cod`, `cp204unx.cod`, and `c320tunx.cod`.
- Firmware command protocol implemented through shared memory registers and `FuncCode`/`FuncArg` handshakes.

## Integration Points

- Exposes `ttyMX` devices with configurable major `172` by default.
- PCI IDs identify supported C218, CP204J, and C320 variants.
- Uses a timer instead of a conventional Linux IRQ handler for periodic firmware interrupt/status processing.
- tty modem-control methods map DTR/RTS/CTS/DSR/DCD to firmware line-control/status commands.

## Risks

- The driver depends on firmware loading and board shared-memory layout; missing or mismatched firmware prevents board initialization.
- Global `moxa_lock` serializes substantial MMIO work, including data copies, so latency can grow with board and port count.
- Polling logic must balance wakeups, RX draining, interrupt acknowledgement, and low-water checks; missed timer rescheduling or readiness state errors can stall I/O.
- Hot-unplug removal waits for ports to close after hangup, so stuck users or tty state can delay teardown.
- Many ring-buffer calculations rely on firmware-provided masks/pages/pointers and direct page switching; invalid firmware state could corrupt I/O behavior.

## Test/Build Signals

- Build requires PCI, firmware loader, and tty support.
- Runtime probe success requires firmware files in the loader path and should log the board name, port count, and firmware-loaded readiness.
- Functional signals include `ttyMX*` device creation, successful open/block-until-ready behavior, RX/TX through firmware rings, DCD hangup behavior, termios baud/flow changes, and clean timer shutdown on module exit.
