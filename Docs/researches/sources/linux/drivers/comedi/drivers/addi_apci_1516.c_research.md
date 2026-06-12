# Research: sources/linux/drivers/comedi/drivers/addi_apci_1516.c

## Purpose
This driver supports three closely related ADDI-DATA digital boards: APCI-1016, APCI-1516, and APCI-2016. It builds a board-specific mix of digital input, digital output, and watchdog subdevices using one shared implementation.

## Important APIs/Data Structures
- `struct apci1516_boardinfo` and `apci1516_boardtypes[]`: define per-board DI channel count, DO channel count, and watchdog presence.
- `struct apci1516_private`: stores watchdog BAR base.
- `apci1516_di_insn_bits()` / `apci1516_do_insn_bits()`: direct register accessors.
- `apci1516_reset()`: clears outputs and resets the optional watchdog.
- `apci1516_auto_attach()` / `apci1516_detach()`: PCI lifecycle handlers.
- Reuses shared helper APIs `addi_watchdog_init()` and `addi_watchdog_reset()`.

## Control Flow
Probe maps the PCI device ID to a board descriptor, allocates private storage, enables PCI resources, and records BAR1 for DIO plus BAR2 for the watchdog block. It always allocates three subdevices, then marks each as active or unused according to board capabilities. The DI subdevice reads the input register, the DO subdevice mirrors hardware state and updates outputs via `comedi_dio_update_state()`, and the third subdevice is either initialized by `addi_watchdog_init()` or marked unused. A final `apci1516_reset()` normalizes outputs and watchdog state.

Detach resets active hardware if `dev->iobase` exists and then relies on `comedi_pci_detach()` for generic resource cleanup.

## Dependencies
- Comedi PCI helper APIs.
- Shared watchdog helper module from `addi_watchdog.c`.
- Standard Comedi DIO helper `comedi_dio_update_state()`.

## Integration Points
This driver is a thin board-selection wrapper around common Comedi DIO semantics and the reusable ADDI watchdog subdevice implementation. It demonstrates how one PCI module can expose different Comedi subdevice layouts from a small board descriptor table.

## Risks
- The driver always allocates three subdevice slots, so userspace must tolerate `COMEDI_SUBD_UNUSED` placeholders on capability-limited boards.
- Output handlers reread hardware state before applying mask updates; unexpected external output changes could perturb cached state.
- Board names in `apci1516_boardtypes[]` omit the `addi_` prefix and must stay aligned with PCI table `driver_data`.

## Test/Build Signals
- The PCI ID table covers three devices with different capabilities, giving a clear matrix for attach-path testing.
- Shared-watchdog integration is a key build/link signal; unresolved watchdog symbols would indicate a build-manifest issue.
- Successful reset on attach and detach is the main hardware-safety signal.
