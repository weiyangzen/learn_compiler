# Research: sources/linux/drivers/comedi/drivers/addi_apci_2200.c

## Purpose
This file drives the ADDI-DATA APCI-2200 relay board. It exposes 8 digital inputs, 16 digital outputs, and a reusable watchdog subdevice.

## Important APIs/Data Structures
- Register map: `APCI2200_DI_REG`, `APCI2200_DO_REG`, `APCI2200_WDOG_REG`.
- `apci2200_di_insn_bits()` / `apci2200_do_insn_bits()`: basic input/output handlers.
- `apci2200_reset()`: clears outputs and resets the watchdog block.
- `apci2200_auto_attach()` / `apci2200_detach()`: PCI lifecycle.
- Shared watchdog hooks: `addi_watchdog_init()`, `addi_watchdog_reset()`.

## Control Flow
Attach enables the PCI device, uses BAR1 as the main register base, allocates three subdevices, and initializes them as DI, DO, and watchdog. The watchdog subdevice is entirely delegated to `addi_watchdog_init()`. After subdevice creation, `apci2200_reset()` drives all outputs low and resets the watchdog registers so the board starts in a safe state. Runtime output updates reread the current output register, merge changes through `comedi_dio_update_state()`, and write the resulting state back.

Detach repeats the reset if the board was initialized and then falls back to generic `comedi_pci_detach()`.

## Dependencies
- Comedi PCI helper APIs.
- Generic DIO state helper.
- Shared ADDI watchdog helper module.

## Integration Points
This is a compact consumer of `addi_watchdog.c`, showing the intended pattern for boards with a dedicated watchdog register block. It plugs into the standard Comedi PCI auto-config path with no async or interrupt handling.

## Risks
- Output state is read back from hardware before modification; any board-specific quirks in the output register would affect software state.
- No interrupt or error reporting path exists, so watchdog and relay failures would not be surfaced through Comedi events.
- The driver assumes BAR1 layout is fixed and simple.

## Test/Build Signals
- Successful attach should always yield exactly three subdevices.
- Build/link correctness depends on `addi_watchdog.o` being selected in the local makefile.
- Safe-state reset on both attach and detach is the main behavioral signal.
