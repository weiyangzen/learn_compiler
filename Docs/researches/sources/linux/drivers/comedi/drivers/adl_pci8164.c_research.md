# Research: sources/linux/drivers/comedi/drivers/adl_pci8164.c

## Purpose
This driver exposes the ADLink PCI-8164 four-axis motion-control board as a set of simple processor-style Comedi subdevices that read and write axis-specific command, status, and buffer registers.

## Important APIs/Data Structures
- Register macros for axis stride and per-axis CMD/MSTS, OTP/SSTS, BUF0, and BUF1 offsets.
- `adl_pci8164_insn_read()` and `adl_pci8164_insn_write()`: generic per-axis register accessors using the subdevice’s private offset.
- `adl_pci8164_auto_attach()`: allocates four `COMEDI_SUBD_PROC` subdevices, each bound to a different register pair.

## Control Flow
Attach enables the PCI device, uses BAR2 as the I/O base, allocates four subdevices, and configures each with identical read/write handlers but different private offsets. Userspace selects the axis via the Comedi channel number and the logical register group via the subdevice index. Reads and writes simply compute `PCI8164_AXIS(chan) + offset` and perform 16-bit I/O cycles for each requested sample.

There is no custom reset, async acquisition, or interrupt support; teardown is fully delegated to `comedi_pci_detach()`.

## Dependencies
- Comedi PCI helper APIs.
- No shared helper modules beyond the core Comedi types and generic PCI wrapper.

## Integration Points
This is a thin low-level driver that uses Comedi mainly as a register-access transport rather than a classic data-acquisition abstraction. The use of `COMEDI_SUBD_PROC` marks it as a procedural/control-plane device.

## Risks
- The driver does not interpret or validate motion-controller commands; it only forwards raw 16-bit register access.
- No interrupt or state-machine support means higher layers must sequence the hardware correctly.
- The subdevice-private offset is stored as a cast pointer, which is common in older drivers but brittle if misused.

## Test/Build Signals
- A correct attach should always yield four `COMEDI_SUBD_PROC` subdevices with four channels each.
- Because behavior is just raw register I/O, meaningful validation requires hardware-specific command/status knowledge outside this file.
- Build complexity is low; probe success is the main signal.
