# Research: sources/linux/drivers/misc/altera-stapl/altera-jtag.h

## Purpose
Defines the JTAG TAP state model and interpreter state shared between Altera bytecode execution and JTAG scan implementation.

## Important APIs/Data Structures
`enum altera_jtag_state` enumerates TAP states from RESET and IDLE through DR and IR paths. `struct altera_jtag` stores current TAP state, scan stop states, pre/post counts, and scan buffers. `struct altera_state` ties an `altera_config` to JTAG state, a print buffer, and the bytecode stack. Function prototypes cover initialization, state transitions, waits, pre/postamble setters, scans, capture scans, and cleanup.

## Control Flow
This header has no executable flow. It defines the state that `altera.c` mutates while dispatching bytecode and that `altera-jtag.c` mutates while driving hardware.

## Dependencies
Requires `struct altera_config` from `<misc/altera.h>` to be visible to users of `struct altera_state`.

## Integration Points
Used by `altera.c` for interpreter state allocation and JTAG opcode dispatch, and by `altera-jtag.c` for implementation. The constants `ALTERA_STACK_SIZE` and `ALTERA_MESSAGE_LENGTH` bound VM stack and print output behavior.

## Risks
The fixed stack size can overflow if bytecode validation is incomplete. State enum numeric values are used as indexes into transition tables, so reordering enum members would break scan routing.

## Test/Build Signals
Compile-time signals include prototype consistency between the header and implementation. Runtime tests should include bytecode programs that exercise all stable stop states and stack-depth limits.
