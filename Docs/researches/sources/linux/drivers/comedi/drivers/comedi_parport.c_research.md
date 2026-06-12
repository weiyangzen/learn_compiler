# Research: sources/linux/drivers/comedi/drivers/comedi_parport.c

## Purpose
`comedi_parport.c` exposes a standard PC parallel port as several Comedi digital subdevices. It maps the data register, status register, and control register directly, and optionally turns the ACK interrupt line into a Comedi command-trigger source.

## Important APIs/data structures
- Register handlers: `parport_data_reg_insn_bits()`, `parport_data_reg_insn_config()`, `parport_status_reg_insn_bits()`, `parport_ctrl_reg_insn_bits()`.
- Interrupt-oriented command handlers: `parport_intr_insn_bits()`, `parport_intr_cmdtest()`, `parport_intr_cmd()`, `parport_intr_cancel()`, `parport_interrupt()`.
- Attachment hook: `parport_attach()`.
- No private structure is needed; state lives in standard Comedi subdevice fields and hardware registers.

## Control flow
- `parport_attach()` reserves the configured I/O region, optionally requests an IRQ, allocates either three or four subdevices, and initializes them as data DIO, status DI, control DO, and optional interrupt-backed DI.
- Data-register configuration toggles the bidirectional enable bit in the control register so the same eight pins can act as inputs or outputs depending on `s->io_bits`.
- Control-register writes preserve the IRQ-enable and bidirectional-enable bits while updating only the low control-line state.
- If an IRQ is configured, `parport_intr_cmdtest()` accepts only a narrow command shape (`TRIG_NOW` start, `TRIG_EXT` scan begin, `TRIG_FOLLOW` convert, `TRIG_COUNT` scan end, `TRIG_NONE` stop).
- `parport_intr_cmd()` enables the hardware IRQ bit; `parport_interrupt()` verifies it is enabled, writes a dummy sample into the Comedi buffer, and signals events.

## Dependencies
- Core Comedi immediate and command APIs.
- Linux I/O port and IRQ infrastructure.
- Manual configuration via `comedi_devconfig` options rather than PCI auto-discovery.

## Integration points
- Registered as a legacy attach/detach Comedi driver with `module_comedi_driver()`.
- Exposes a cheap general-purpose DIO endpoint for systems with a parallel port.
- Optional IRQ mode integrates with Comedi async command handling, but only as an event-notification source rather than real sampled digital data.

## Risks
- The interrupt-backed subdevice always returns zero on reads and uses the buffer only as a wakeup/event signal, which may surprise consumers expecting sampled pin state.
- Hardware semantics are tied to legacy parallel-port electrical behavior, including inverted/bidirectional control details outside this driver’s abstractions.
- Attachment requires manual I/O base and optional IRQ values, so misconfiguration is easy.

## Test/build signals
- Source metadata says the driver `works in immediate mode`, which also implicitly warns that IRQ/command behavior is narrower.
- Attach-time success is visible through region reservation and optional IRQ acquisition.
- Runtime validation is straightforward: write/read the data and control lines, observe status-line reads, and if configured, trigger pin 10 interrupts to verify command wakeups.
