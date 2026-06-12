# Research: sources/linux/drivers/comedi/drivers/amplc_pc263.c

## Purpose
- Implements the legacy Comedi ISA driver for the Amplicon PC263 relay board.
- Exposes one 16-channel digital-output subdevice whose bits drive reed relays.
- Keeps the software state synchronized with hardware and allows reading the current relay state.

## Important APIs and Data Structures
- `struct pc263_board`: minimal board-name descriptor for legacy Comedi board selection.
- `pc263_do_insn_bits()`: updates relay outputs in two 8-bit register writes and returns the current software state.
- `pc263_attach()`: requests the I/O region, allocates one subdevice, and snapshots the initial relay state from hardware.

## Control Flow
- Attach validates a 2-byte I/O region, allocates one subdevice, and configures it as `COMEDI_SUBD_DO`.
- The initial relay state is read from the two output registers and stored in `s->state`.
- Later `insn_bits` writes only touch hardware when the requested state changes, using `comedi_dio_update_state()`.

## Dependencies
- Uses only legacy Comedi attach/detach infrastructure and generic digital-I/O helpers.
- Has no sibling helper-file dependency.

## Integration Points
- Userspace sees a normal Comedi DO subdevice even though the physical outputs are relays rather than logic outputs.
- Hardware readback is simple because relay state is directly readable from the same output registers.

## Risks
- The driver is ISA-only and very small, so modern test coverage is likely limited.
- There is no interrupt, command, or direction-control path; all behavior is synchronous relay state control.
- Any mismatch between software `s->state` and hardware would only be corrected by a fresh hardware read, which happens at attach time only.

## Test/Build Signals
- Built as a legacy Comedi driver through `module_comedi_driver(amplc_pc263_driver)`.
- The source labels the driver `Status: works`.
- Successful build depends only on generic legacy Comedi infrastructure.
