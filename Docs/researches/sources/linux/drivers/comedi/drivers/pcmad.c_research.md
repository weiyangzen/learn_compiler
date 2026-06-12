# Research: sources/linux/drivers/comedi/drivers/pcmad.c

## Purpose
`pcmad.c` is a minimal analog-input driver for the Winsystems PCM-A/D12 and PCM-A/D16. It only implements immediate AI reads, with board differences limited to converter resolution and user-selected wiring/encoding options.

## Important APIs and Data Structures
- `struct pcmad_board_struct` only stores the board name and AI `maxdata`, reflecting how small the implementation is.
- `pcmad_ai_eoc()` polls the status register until the low two bits indicate conversion completion.
- `pcmad_ai_insn_read()` triggers conversions, waits for EOC, reads two bytes, applies the 12-bit right shift for PCM-A/D12, and optionally flips the sign bit when the configured range is bipolar.
- `pcmad_attach()` interprets config options to choose differential versus single-ended channel count and unipolar versus bipolar range.

## Control Flow
- Attach reserves four I/O ports, allocates a single AI subdevice, and configures its shape from user options.
- Each AI instruction iteration writes the channel number to the convert register, waits for `pcmad_ai_eoc()`, reads the sample, applies board-specific formatting, and stores it in the result array.

## Dependencies
- Uses only core Comedi legacy APIs and standard I/O helpers.
- Behavior depends on user configuration matching hardware jumpers for reference mode and encoding.

## Integration Points
- The driver exports one AI subdevice with no command mode, no IRQ use, and no DMA integration.
- Range handling is delegated to Comedi's generic range helpers such as `comedi_range_is_bipolar()`.

## Risks
- The source comments describe option indices differently from the code. The attach logic checks `it->options[1]` for differential mode and `it->options[2]` for bipolar range, while the header comment labels those as IRQ and analog-reference options. That mismatch is the main maintenance risk in this file.
- There is no validation against impossible jumper/software combinations.

## Test and Build Signals
- The file is marked untested.
- Build validation is simple because the implementation has no external subsystem dependencies beyond core Comedi.
