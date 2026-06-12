# Research: sources/linux/drivers/comedi/drivers/pcmda12.c

## Purpose
`pcmda12.c` is a focused analog-output driver for the Winsystems PCM-D/A-12. It implements only instruction-based AO read/write behavior and supports the board's special simultaneous-transfer mode.

## Important APIs and Data Structures
- `pcmda12_ranges` declares the three jumper-selected hardware output spans exposed to Comedi.
- `struct pcmda12_private` stores a single policy bit, `simultaneous_xfer_mode`.
- `pcmda12_ao_insn_write()` writes LSB then MSB to the channel register pair, optionally triggers immediate hardware update by reading the same register, and maintains Comedi readback state.
- `pcmda12_ao_insn_read()` triggers the simultaneous-transfer latch if that mode is active, then uses `comedi_readback_insn_read()` as the logical read implementation.
- `pcmda12_ao_reset()` zeroes all eight channel registers and forces one transfer.

## Control Flow
- Attach validates the 16-byte address requirement with a stricter 32-byte alignment assumption, allocates private state, allocates one AO subdevice, and enables Comedi readback storage.
- If simultaneous-transfer mode is disabled, each write both stages data and commits it immediately.
- If simultaneous-transfer mode is enabled, writes only preload channel registers; the next AO read from any channel triggers all outputs to update simultaneously.

## Dependencies
- Uses only core Comedi legacy driver facilities and standard port I/O.
- The driver trusts jumper-selected output range settings and does not dynamically program hardware range.

## Integration Points
- It is a single-subdevice driver registered through `module_comedi_driver()`.
- Readback integration is important because the board has no obvious hardware read path; logical reads come from Comedi's cached output state.

## Risks
- The driver documentation explicitly states that Comedi range selection is ignored by the hardware because output range is jumper-controlled, so software and physical range can drift.
- Simultaneous-transfer mode changes the semantics of an AO read by making it a hardware commit operation, which is unusual and could surprise callers.

## Test and Build Signals
- The file is marked works.
- The reset path and the use of `comedi_alloc_subdev_readback()` are the main signs that the output path was designed for practical use rather than as a skeleton.
