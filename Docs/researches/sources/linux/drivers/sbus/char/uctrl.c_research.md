# Research: sources/linux/drivers/sbus/char/uctrl.c

## Purpose
Implements the Tadpole TS102 microcontroller `/dev/uctrl` misc driver, reading event and external status from the microcontroller through SBUS-mapped registers.

## Important APIs/Data Structures
`struct uctrl_regs` and `struct ts102_regs` describe register layout. `struct uctrl_txn` represents a microcontroller transaction, and `struct uctrl_status` caches status fields. `enum uctrl_opcode` lists many read/control opcodes, though this file uses mainly `READ_EVENT_STATUS` and `READ_EXTERNAL_STATUS`. File operations are `uctrl_open` and `uctrl_ioctl`; transaction helpers are `uctrl_do_txn`, `uctrl_get_event_status`, and `uctrl_get_external_status`.

## Control Flow
Probe allocates driver state, maps registers, requests an IRQ, registers the misc device, enables receive-not-empty interrupts, logs hardware info, reads initial event/external status, and stores global state. Opening the device takes `uctrl_mutex` and refreshes event and external status. `uctrl_do_txn` clears status, writes opcode and optional input bytes, reads an acknowledgement, then reads requested output bytes through polling macros. Remove deregisters the misc device, frees IRQ, unmaps registers, and frees state.

## Dependencies
Depends on OF platform devices, SBUS register accessors, SPARC IRQ/MMIO APIs, miscdevice infrastructure, delays, mutexes, and OpenPROM-related SPARC headers.

## Integration Points
The OF match binds nodes named `uctrl`. The driver registers `/dev/uctrl` at `UCTRL_MINOR`; current ioctl support rejects all commands, so the meaningful behavior is probe/open-time status collection and debug logging.

## Risks
The global singleton `global_driver` means only one controller is supported and `uctrl_open` assumes probe succeeded. The polling macros use fixed limits and do not return explicit timeout errors. `uctrl_ioctl` has no implemented commands despite the large opcode list. Interrupt handling currently only returns `IRQ_HANDLED`, so all transaction progress is polling-based.

## Test/Build Signals
Build with `CONFIG_TADPOLE_TS102_UCTRL`. Runtime tests should verify OF probe, register mapping, IRQ request, misc registration, successful open status transactions, invalid ioctl returning `-EINVAL`, and clean remove after IRQ and mapping setup.
