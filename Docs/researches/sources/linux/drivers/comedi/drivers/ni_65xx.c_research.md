# Research: sources/linux/drivers/comedi/drivers/ni_65xx.c

## Purpose
This file implements a shared PCI driver for many NI 65xx static DIO boards. It normalizes board variants with DI-only, DO-only, or bidirectional ports, supports optional input filtering and edge interrupts, and carries a compatibility switch for historically inverted outputs on some boards.

## Important APIs/data structures
- `struct ni_65xx_board` describes per-board port counts and whether legacy output inversion used to apply.
- `ni_65xx_num_ports()` derives the register span from board metadata.
- `ni_65xx_dio_insn_config()` handles filter programming plus direction changes for true DIO ports.
- `ni_65xx_dio_insn_bits()` reads/writes arbitrary port windows and folds legacy inversion into `s->io_bits`.
- `ni_65xx_update_edge_detection()` and `ni_65xx_disable_edge_detection()` manage rising/falling edge enable registers.
- `ni_65xx_interrupt()` and the `ni_65xx_intr_*` command handlers expose edge interrupts as a Comedi command source.

## Control flow
- `ni_65xx_auto_attach()` selects board metadata, enables PCI, programs the MITE window to BAR1, maps MMIO, clears pending interrupts, optionally requests an IRQ, and allocates four subdevices.
- Subdevice layout is board-dependent: DI, DO, DIO, and a 1-channel interrupt DI subdevice. Unsupported roles become `COMEDI_SUBD_UNUSED`.
- Input filter configuration rounds nanoseconds to 200 ns increments and writes a shared 20-bit interval register plus per-port enable bits.
- Output writes first read the current register byte, remove masked bits, merge requested bits, then reapply inversion if needed before writing back.
- At the end of attach, the driver disables all filters and clears edge-detection state for a predictable baseline.

## Dependencies
- Uses Comedi PCI helpers and generic instruction helpers from `comedi_pci.h`.
- Depends on Linux MMIO/IRQ/PCI APIs and a small embedded MITE window-setup sequence.
- Uses `module_param_named()` to expose `legacy_invert_outputs`.

## Integration points
- Registered as `ni_65xx` with a large PCI ID table covering PCI/PXI 6509, 651x, 652x, and 6528 devices.
- The interrupt subdevice integrates with Comedi command semantics via `SDF_CMD_READ`, `do_cmdtest`, `do_cmd`, and `cancel`.
- Board capabilities are represented entirely through `struct ni_65xx_board`, so new variants plug in through table entries rather than new control paths.

## Risks
- The file comments already warn that the interrupt subdevice is probably broken on most boards except perhaps the 6514.
- `INSN_CONFIG_CHANGE_NOTIFY` only updates channels 0-31 and explicitly clears 32-95, so it intentionally exposes a restricted interrupt window even on larger boards.
- Direction control is only valid on `COMEDI_SUBD_DIO`; callers targeting pure DI/DO subdevices get `-EINVAL`.

## Test/build signals
- Build signal: single PCI module with a compile-time PCI ID table and a documented module parameter.
- Runtime signal: attach logs board name and raw ID register value through `dev_info()`.
- No unit tests exist; practical confidence comes from attach success, correct port role creation, and whether IRQ-capable boards produce edge events through the command subdevice.
