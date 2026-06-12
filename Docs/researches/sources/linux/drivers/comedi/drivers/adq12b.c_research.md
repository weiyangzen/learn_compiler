# Research: sources/linux/drivers/comedi/drivers/adq12b.c

## Purpose
- Implements a legacy Comedi ISA driver for the MicroAxial ADQ12-B acquisition card.
- Exposes one analog-input subdevice plus simple digital input and digital output subdevices.
- Deliberately omits pacer-driven acquisition even though timer/pacer registers exist on the board.

## Important APIs and Data Structures
- `struct adq12b_private`: caches the last control-register value so channel/range writes can be skipped when unchanged.
- `adq12b_ai_insn_read()`: handles mux/range programming, conversion triggering, timeout waiting, and sample assembly.
- `adq12b_di_insn_bits()` and `adq12b_do_insn_bits()`: expose the 5 DI channels and 8 DO channels.
- `comedi_timeout()` with `adq12b_ai_eoc()`: polls the end-of-conversion bit.

## Control Flow
- `adq12b_attach()` requests the I/O region, allocates private state, and creates 3 subdevices.
- Analog input mode depends on attach options: bipolar vs unipolar range table and single-ended vs differential channel count.
- `adq12b_ai_insn_read()` updates the control register only when the chanspec changes, waits for mux settling, triggers conversion by reading `ADLOW`, polls EOC, then reads `ADHIG` and `ADLOW`.
- Digital input reads bits 0-4 from the status/input register.
- Digital output updates each changed bit by encoding the target channel number and value into `ADQ12B_OUTBR`.

## Dependencies
- Uses legacy Comedi attach/detach flow from `comedidev.h`.
- Requires basic port I/O helpers and Comedi timeout support.
- Does not depend on other local helper files.

## Integration Points
- Attach-time options directly map hardware jumper selections into Comedi subdevice shape.
- The driver assumes a fixed 16-byte register window and fixed jumper-selected I/O base.
- There is no async command integration; all acquisition is synchronous instruction I/O.

## Risks
- The top-of-file comments say “Digital output is subdevice 1”, but the implementation uses subdevice 2; that is a documentation mismatch.
- Pacer support is explicitly absent even though timer-related registers are named.
- Analog input triggering relies on read side effects (`ADLOW` retriggers conversion), which is easy to misunderstand during maintenance.
- The driver is old and ISA-only, so validation coverage is likely thin on modern kernels.

## Test/Build Signals
- Built as a legacy Comedi module through `module_comedi_driver(adq12b_driver)`.
- The file reports `Status: works`.
- Successful build requires only generic Comedi legacy-driver infrastructure; no PCI or sibling helper files are involved.
