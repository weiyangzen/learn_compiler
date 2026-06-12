# Research: sources/linux/drivers/block/swim_asm.S

## Purpose
This 68k assembly file provides the timing-sensitive low-level read routines used by the SWIM floppy driver to detect MFM address marks, read sector headers, and extract sector payload bytes from the controller.

## Important APIs/Data Structures
- Exports `swim_read_sector_header` and `swim_read_sector_data`, which are declared in `swim.c`.
- Defines register offsets matching the SWIM hardware layout and field offsets matching `struct sector_header`.
- Internal helpers `mfm_read_addrmark` and `mfm_read_data` poll the handshake/status registers, look for the expected MFM sync/address mark bytes, then read header or 512-byte data payload plus CRC bytes.

## Control Flow
`swim_read_sector_header` saves registers, calls `mfm_read_addrmark`, and returns `0` or `-1`. `mfm_read_addrmark` repeatedly reinitializes controller mode, waits for the address-mark pattern, then reads track/side/sector/size/CRC bytes into the caller’s header buffer. `swim_read_sector_data` similarly calls `mfm_read_data`, which finds the data mark, copies sector bytes into the caller buffer, reads trailing CRC, and returns the number of bytes read or `-1`.

## Dependencies
This code is tightly coupled to the SWIM register map and to the C driver’s `struct sector_header` layout and external symbol declarations.

## Integration Points
`swim.c` calls these routines inside `swim_read_sector`, wrapping them with higher-level track/head/sector selection and retry logic. They are the only part of the SWIM stack that directly performs byte-by-byte MFM decoding.

## Risks
The file is inherently fragile: it depends on exact timing, on 68k calling conventions, and on matching structure offsets with the C code. Any change to the controller programming sequence or header layout can silently corrupt reads.

## Test/Build Signals
There are no selftests. Build validation is architecture-specific assembly success. Runtime validation is indirect through `swim.c`: correct sector-header recognition and exact 512-byte sector reads without CRC/path timing failures.
