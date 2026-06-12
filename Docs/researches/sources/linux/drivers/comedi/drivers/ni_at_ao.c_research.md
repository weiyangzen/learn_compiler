# Research: sources/linux/drivers/comedi/drivers/ni_at_ao.c

## Purpose
This file supports legacy AT-AO-6 and AT-AO-10 ISA analog output boards. It provides direct analog output writes, an 8-bit digital I/O block, and internal calibration DAC access, but no streaming command support.

## Important APIs/data structures
- `struct atao_board` distinguishes the 6-channel and 10-channel variants.
- `struct atao_private` caches command-register state and stores calibration DAC readback bytes.
- `atao_select_reg_group()` flips the shared command-register bank between normal and secondary register groups.
- `atao_ao_insn_write()` writes AO values with `comedi_offset_munge()` because the hardware expects two’s-complement coding.
- `atao_dio_insn_bits()` and `atao_dio_insn_config()` implement split-nibble DIO direction control.
- `atao_calib_insn_write()` serializes 11-bit channel/value payloads into the TrimDAC interface.

## Control flow
- `atao_attach()` reserves the I/O region, allocates private state and the 8254 pacer block, allocates four subdevices, initializes AO/DIO/calibration subdevices, leaves EEPROM support unused, and calls `atao_reset()`.
- Reset clears command registers, puts the two counters into a known mode, clears FIFO and interrupt latches in the secondary register group, and restores the primary group.
- AO writes special-case channel 0 by switching register groups before and after the write loop.
- DIO configuration maps channels 0-3 and 4-7 onto separate output-enable bits in `cfg3`.

## Dependencies
- Uses core Comedi services and `comedi_8254.h`.
- Talks directly to ISA port registers with `outw()/inw()`.
- Does not depend on other local source files in this subset.

## Integration points
- Registered as `ni_at_ao` with legacy attach semantics and board selection by driver table.
- Exposes a `COMEDI_SUBD_CALIB` interface so user space can rewrite on-board TrimDAC values.
- Range selection for AO is driven by user configuration option `[3]`, matching board jumper state rather than runtime autodetection.

## Risks
- Only the last value in a calibration write sequence is meaningful; earlier values in the same instruction are discarded by design.
- The EEPROM subdevice is left `COMEDI_SUBD_UNUSED`, so calibration persistence is not surfaced here.
- Channel-0 register-group switching is hardware-specific and easy to break if register layout assumptions change.

## Test/build signals
- Build signal: single legacy Comedi module with two board names.
- Runtime signal: attach requires successful 8254 allocation and I/O-region reservation.
- No in-file tests exist; practical validation is limited to AO readback updates, DIO direction toggling, and successful calibration serial writes.
