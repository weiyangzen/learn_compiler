# Research: sources/linux/drivers/misc/altera-stapl/altera-jtag.c

## Purpose
Implements the JTAG state machine and scan primitives used by the Altera Jam/STAPL bytecode interpreter.

## Important APIs/Data Structures
`struct altera_jtag_machine` and `altera_transitions[]` model TAP state transitions. `altera_jtag_path_map[]` guides state routing. Public helpers include `altera_jinit()`, pre/postamble setters, `altera_goto_jstate()`, wait helpers, `altera_irscan()`, `altera_drscan()`, capture variants `altera_swap_ir()` and `altera_swap_dr()`, and `altera_free_buffers()`.

## Control Flow
Initialization resets `struct altera_jtag` state and buffers. State changes call the board-provided `config->jtag_io()` callback with TMS/TDI/read-TDO flags. Scan operations choose a start path from current TAP state, allocate or reuse an IR/DR buffer, concatenate preamble, target data, and postamble, shift bits through `alt_jtag_irscan()` or `alt_jtag_drscan()`, optionally extract captured target bits, then move to the configured stop state.

## Dependencies
Depends on firmware/slab/delay helpers, `<misc/altera.h>` for `struct altera_config`, local `altera-jtag.h`, and the JTAG callback in `config->jtag_io`.

## Integration Points
`altera.c` maps bytecode opcodes such as IRSCAN, DRSCAN, WAIT, IRSTOP, DRSTOP, and scan-with-capture to these functions. Hardware access is abstracted through the callback, with `altera-lpt.c` providing an optional default implementation.

## Risks
Correctness depends on exact TAP transitions and bit ordering. Buffers are manually sized and reused, so count/length mistakes can corrupt scan data. The code assumes synchronous, reliable `jtag_io()` behavior and reports remote scan failures mostly as `-EREMOTEIO`.

## Test/Build Signals
Build validation should link with `altera.c` and compile both callback configurations. Runtime signals include reaching RESET/IDLE from unknown state, successful IR/DR scan lengths with pre/post padding, capture data matching expected TDO, and cleanup resetting the TAP before freeing buffers.
