# Research: sources/linux/drivers/comedi/drivers/adv_pci1760.c

## Purpose
- Implements the Comedi PCI driver for the Advantech PCI-1760 relay and isolated-input board.
- Exposes digital inputs, digital outputs, and a 2-channel PWM subdevice.
- Talks to the board through command/feedback mailboxes instead of direct per-feature register writes.

## Important APIs and Data Structures
- `pci1760_send_cmd()` and `pci1760_cmd()`: write mailbox commands, poll for completion, clear stale command echoes, and retry on timeout.
- `pci1760_do_insn_bits()` and `pci1760_di_insn_bits()`: expose output-state setting and mailbox-backed input sampling.
- `pci1760_pwm_insn_config()`: maps Comedi PWM/counter configuration instructions to mailbox commands.
- `pci1760_pwm_ns_to_div()`: converts nanoseconds to the board’s 100 microsecond PWM timebase.
- `pci1760_reset()`: sends a fixed command sequence to disable counters, filters, pattern matching, and interrupt-related features.

## Control Flow
- `pci1760_auto_attach()` enables PCI, maps BAR0, resets the board, allocates four subdevices, and snapshots DO state using `PCI1760_CMD_GET_DO`.
- DO writes update Comedi state first, then issue `PCI1760_CMD_SET_DO`.
- DI reads return the isolated input snapshot from incoming mailbox byte 3.
- PWM configuration uses `INSN_CONFIG_ARM`, `DISARM`, `PWM_OUTPUT`, and status query operations, converting them into mailbox commands for period registers and enable bits.
- A nominal counter subdevice slot exists but is left `COMEDI_SUBD_UNUSED`.

## Dependencies
- Uses Comedi PCI helpers from `comedi_pci.h`.
- Depends on generic Comedi PWM/counter instruction constants.
- Does not require any sibling helper file; the mailbox protocol is encoded locally.

## Integration Points
- The driver uses BAR0 mailbox and interrupt-control registers, but it does not request or service PCI interrupts.
- Comedi digital-output state is mirrored in software and in board firmware via mailbox commands.
- PWM behavior is limited by the board timebase and command protocol rather than by a generic 8254-style counter block.

## Risks
- The file marks the driver as untested.
- All hardware interaction depends on mailbox polling and timeout/retry logic; command failure becomes `-ETIMEDOUT`.
- PWM granularity is coarse at 100 microseconds, and unsupported rounding requests are rejected.
- The reset path configures many counter-related features, but the counter subdevice is not actually exposed, so that surface is incomplete from a userspace perspective.

## Test/Build Signals
- Built as a PCI Comedi driver through `module_comedi_pci_driver(pci1760_driver, pci1760_pci_driver)`.
- The source labels the driver `Status: untested`.
- Successful build requires standard Comedi PCI support and PWM instruction definitions.
