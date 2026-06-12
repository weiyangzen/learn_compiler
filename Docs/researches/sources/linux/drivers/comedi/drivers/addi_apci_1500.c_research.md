# Research: sources/linux/drivers/comedi/drivers/addi_apci_1500.c

## Purpose
This driver handles the ADDI-DATA APCI-1500 mixed digital I/O board. It exposes 16 digital inputs, 16 digital outputs, and a three-channel counter/timer subdevice built around a Zilog Z8536 CIO, with optional interrupt-driven digital pattern detection.

## Important APIs/Data Structures
- `struct apci1500_private`: tracks AMCC BAR, add-on BAR, timer clock source, and cached trigger-pattern masks/transitions/polarities for AND/OR modes.
- Z8536 helpers: `z8536_read()`, `z8536_write()`, `z8536_reset()`, `apci1500_port_enable()`, `apci1500_timer_enable()`, `apci1500_ack_irq()`.
- Interrupt and async DI path: `apci1500_interrupt()`, `apci1500_di_cmdtest()`, `apci1500_di_cmd()`, `apci1500_di_inttrig_start()`, `apci1500_di_cancel()`, `apci1500_di_cfg_trig()`.
- I/O handlers: `apci1500_di_insn_bits()`, `apci1500_do_insn_bits()`.
- Timer/counter handlers: `apci1500_timer_insn_config()`, `apci1500_timer_insn_write()`, `apci1500_timer_insn_read()`.

## Control Flow
Attach allocates device-private state, enables PCI resources, binds BARs for the Z8536 core, AMCC bridge, and add-on registers, hard-resets the Z8536, optionally requests a shared IRQ, and allocates three subdevices. The DI subdevice becomes async-capable when IRQs are present; the DO subdevice mirrors output state into the add-on output register; the timer subdevice exposes the Z8536 counter/timer channels through `INSN_CONFIG`, read, and write operations.

Digital interrupt acquisition is a two-stage flow. First, userspace programs AND or OR pattern detection with `INSN_CONFIG_DIGITAL_TRIG`, which updates cached per-port pattern masks, transitions, and polarity. Then `do_cmd` installs `apci1500_di_inttrig_start()` as an internal trigger callback. When that callback fires, it writes the selected pattern data into Z8536 port A/B trigger registers, enables per-port interrupt logic, and finally enables the board-level interrupt. The IRQ handler acknowledges Z8536 sources, translates them into a compact status byte that includes input events plus diagnostic errors, writes one sample to the async buffer, and dispatches events.

Timer control translates selected `INSN_CONFIG_*` operations into Z8536 mode and reload register writes. It simulates 8254-like modes, allows clock-source and gate-source selection, arms/disarms individual timer channels, and reports counter status from Z8536 status bits.

## Dependencies
- Comedi PCI helper and async frameworks.
- AMCC S5933 bridge support.
- Z8536 register definitions from `z8536.h`.
- Linux IRQ/spinlock infrastructure.

## Integration Points
This driver is tightly coupled to the shared Comedi async command model for interrupt-driven DI sampling and to generic DIO helpers for output state maintenance. It does not use `addi_watchdog`; instead, timer/watchdog-like behavior is implemented directly through Z8536 channels.

## Risks
- The DI async path is configuration-heavy and depends on cached pattern state; a valid command can still fail at start time if the requested trigger combination was never configured.
- Comments acknowledge uncertainty about some port-C wiring and some diagnostic semantics, so full hardware behavior may not be completely characterized.
- Only IRQ-equipped systems get async pattern-detection support.
- The timer API simulates 8254 modes over Z8536 semantics, which may not perfectly match edge cases expected by userspace.

## Test/Build Signals
- Successful attach should produce three subdevices with the DI subdevice gaining `SDF_CMD_READ` only when IRQ allocation succeeds.
- Pattern-trigger validation rejects illegal AND-mode edge setups, which is a strong functional signal.
- The AMCC interrupt enable sequence near the end of attach is a critical integration point for real hardware testing.
