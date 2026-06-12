# Research: sources/linux/drivers/comedi/drivers/addi_apci_1564.c

## Purpose
This driver supports the ADDI-DATA APCI-1564 digital I/O board, a relatively feature-rich card with 32 DI, 32 DO, change-of-state interrupts, watchdog, timer, counters, and diagnostic inputs. It exposes seven Comedi subdevices and multiplexes several interrupt sources into one async event stream.

## Important APIs/Data Structures
- `struct apci1564_private`: stores EEPROM, timer, and optional counter base addresses plus cached COS mode registers.
- Hardware helpers: `apci1564_reset()` and `apci1564_interrupt()`.
- DIO/diagnostic handlers: `apci1564_di_insn_bits()`, `apci1564_do_insn_bits()`, `apci1564_diag_insn_bits()`.
- COS async path: `apci1564_cos_insn_config()`, `apci1564_cos_insn_bits()`, `apci1564_cos_cmdtest()`, `apci1564_cos_cmd()`, `apci1564_cos_cancel()`.
- Timer/counter handlers: `apci1564_timer_insn_config()`, `apci1564_timer_insn_write()`, `apci1564_timer_insn_read()`, `apci1564_counter_insn_config()`, `apci1564_counter_insn_write()`, `apci1564_counter_insn_read()`.
- Shared headers `addi_tcw.h` and `addi_watchdog.h`.

## Control Flow
Auto-attach allocates private data, enables PCI, reads an EEPROM register to distinguish PLD revision 1.x from 2.x, and from that decides where the main I/O window, timer block, and optional counter block live. It resets all board functions, optionally requests a shared IRQ, then allocates seven subdevices: DI, DO, COS async DI, timer, optional counter, watchdog, and diagnostic DI.

COS interrupts are configured through `INSN_CONFIG_DIGITAL_TRIG`, which updates cached mode words for channels 4-19 only and selects OR/edge versus AND/level logic. Starting a COS command writes those mode words to hardware and enables DI IRQs. Timer and counter subdevices do not use Comedi async commands; instead, they expose control via `INSN_CONFIG` operations that directly manipulate generic ADDI timer/counter/watchdog registers.

The interrupt handler clears and aggregates multiple independent event sources. It samples COS state, timer overflow, and up to three counter IRQs, sets event bits in `s->state`, writes one sample to the async buffer if any event occurred, and dispatches the result through `comedi_handle_events()`. That makes the COS subdevice’s async sample format the integration point for several hardware blocks, not just digital inputs.

## Dependencies
- Comedi PCI and async frameworks.
- Shared ADDI timer/counter/watchdog register definitions from `addi_tcw.h`.
- Shared watchdog helper from `addi_watchdog.c`.
- Linux IRQ support.

## Integration Points
This driver is one of the stronger examples of mixed-signal Comedi integration: plain instruction-based subdevices coexist with one IRQ-driven async subdevice that carries multiplexed board event information. It also depends on board-revision probing to place subdevice register windows correctly.

## Risks
- The source comments explicitly note incomplete datasheet coverage for timer clock source semantics and counter modes; those interfaces are functional but partly heuristic.
- `dev->read_subdev` is shared across COS, timer, and counter events, so consumers must understand the packed event format in `s->state`.
- PLD revision misdetection would corrupt all later register addressing.
- Counter support only exists on revision-2.x style mappings; revision-1.x boards get an unused counter subdevice.

## Test/Build Signals
- Successful probe should yield seven subdevices with the counter subdevice active only when the revision exposes counter registers.
- The interrupt sample bit layout documented in the file is the key runtime validation contract.
- Build and link depend on both `addi_tcw.h` definitions and the separate `addi_watchdog.o` helper selected in the local makefile.
