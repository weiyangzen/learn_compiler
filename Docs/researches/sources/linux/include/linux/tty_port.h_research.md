# Research: sources/linux/include/linux/tty_port.h

## Purpose
This header defines the `tty_port` abstraction that stores per-port state shared by serial-like drivers and the TTY core.

## Important APIs/data structures
- `struct tty_port_operations` provides carrier, DTR/RTS, shutdown, activate, and destruct callbacks.
- `struct tty_port_client_operations` receives data, lookahead data, and write-wakeup notifications.
- `struct tty_port` stores flip buffers, TTY back pointers, operations, locks, wait queues, xmit FIFO, counters, flags, console pointer, kref, and client data.
- Helpers manage initialization, workqueue/device linking, device registration, transmit buffer allocation, flags, TTY references, carrier control, hangup, block-until-ready, close/open/install, and scoped TTY references.

## Control flow
Drivers initialize a port, link it to a driver/device, allocate transmit storage, open through `tty_port_open()` or install through `tty_port_install()`, manage carrier and modem lines through callbacks, and close/hang up while updating active/initialized flags and references.

## Dependencies
The header includes kfifo, kref, mutex, TTY buffer, and wait queue support. Scoped TTY guards are available under `CONFIG_TTY`.

## Integration points
It integrates serial drivers, USB serial-like ports, console objects, flip-buffer receive paths, TTY driver registration, and line-discipline wakeups.

## Risks
Port flags must reflect actual hardware state and open lifecycle. Back pointers to `tty_struct` have limited validity and require helper access. Close/hangup and carrier waits are race-prone without correct locking.

## Test/build signals
Signals include port init/destroy, device registration/unregistration, open/close/hangup, carrier wait behavior, xmit buffer allocation/free, scoped TTY guard builds, and receive/write wakeup callbacks.
