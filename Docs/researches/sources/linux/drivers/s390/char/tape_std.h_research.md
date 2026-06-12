# Research: sources/linux/drivers/s390/char/tape_std.h

## Purpose
`tape_std.h` declares standard tape command constants, sense-bit masks, and helper APIs used by s390 tape disciplines and frontends.

## Important APIs/Data Structures
The header defines `MAX_BLOCKSIZE`, command opcodes such as `READ_FORWARD`, `WRITE_CMD`, `REWIND`, `WRITETAPEMARK`, `ASSIGN`, `LOCATE`, and `READ_BLOCK_ID`, plus sense-byte masks for command reject, intervention required, write protect, beginning-of-tape, and related conditions. It declares standard request builders, assignment helpers, `MT*` operation handlers, `tape_std_process_eov()`, and `enum s390_tape_type`.

## Control Flow
There is no runtime flow in the header. Its declarations describe helpers implemented in `tape_std.c` and invoked by backend disciplines such as `tape_3490.c`.

## Dependencies
Consumers need `struct tape_device`, `struct tape_request`, Linux tape operation numbers from `mtio.h` via `tape.h`, and s390 integer types for block IDs.

## Integration Points
`tape_std.c` implements these prototypes. `tape_3490.c` consumes the command constants, sense masks, and operation helpers. `tape_char.c` uses termination and end-of-volume helpers when servicing user I/O.

## Risks
Opcode and sense-bit values are hardware contracts; changing them would silently alter channel programs and error recovery. `MAX_BLOCKSIZE` is enforced by the generic IDAL allocation path, so consumers must keep frontend limits aligned with this header.

## Test/Build Signals
Build validation requires matching prototypes between the header and implementation and correct inclusion wherever standard tape helpers are used. Runtime signals are indirect through successful tape assignment, motion commands, block I/O, and sense-data handling.
