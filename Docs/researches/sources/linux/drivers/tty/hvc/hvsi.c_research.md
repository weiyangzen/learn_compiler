# Research: sources/linux/drivers/tty/hvc/hvsi.c

## Purpose
This file is the older standalone tty driver for IBM Host Virtual Serial Interface terminals. Unlike `hvc_vio` plus `hvsi_lib`, it registers its own `hvsi` tty driver and console while speaking the HVSI protocol directly over hypervisor virtual terminal calls.

## Important APIs/data structures
`struct hvsi_struct` stores tty port state, write and handshake work, wait queues, locks, throttle/output/input buffers, vterm/IRQ IDs, sequence number, modem-control bits, protocol state, and flags. Protocol states include `HVSI_CLOSED`, version-query states, `HVSI_OPEN`, modem-control wait, and `HVSI_FSP_DIED`. `hvsi_ops` defines tty operations; `hvsi_console` defines the console.

## Control flow
Console init scans device-tree `hvterm-protocol` nodes, initializes up to four ports, maps IRQs, and registers the console. Console setup handshakes, reads modem control, raises DTR, and marks the port as console. Device init allocates/registers the tty driver and requests IRQs. The interrupt handler drains all pending HVSI packets, dispatches data/control/query/response packets, schedules re-handshake work when the service processor restarts, and pushes tty flip buffers. Tty writes packetize data into HVSI data packets and reschedule delayed work until buffered output drains.

## Dependencies
It depends on PowerPC hypervisor console calls, VIO IRQ signaling, Open Firmware IRQ mapping, tty/console APIs, workqueues, wait queues, sysrq, and `asm/hvsi.h`.

## Integration points
It is a separate tty driver named `hvsi` on major 229 minor base 128, not an `hv_ops` backend for `hvc_console.c`. It shares the same HVSI wire protocol as `hvsi_lib.c` but implements its own state machine.

## Risks
The state machine is sensitive to partial packets, malformed packet resynchronization, service processor resets, and close/open races. `hvsi_set_mctrl()` only controls DTR. Throttle overflow buffering is explicitly uncertain in comments. `hvsi_drain_input()` uses a time comparison that deserves scrutiny because it controls stale input discard.

## Test/build signals
Build coverage requires PowerPC VIO/HVSI definitions. Runtime signals include `/dev/hvsi*` creation, console registration, IRQ-driven packet receive, handshake success, modem-control updates, service-processor restart handling, and close flushing via `emptyq`.
