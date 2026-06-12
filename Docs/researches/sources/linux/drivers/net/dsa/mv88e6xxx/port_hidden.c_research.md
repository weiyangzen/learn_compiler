# Research: sources/linux/drivers/net/dsa/mv88e6xxx/port_hidden.c

## Purpose

This file implements access to hidden port registers used on mv88e6390 and mv88e6341-class devices for debug, development, and errata handling. The visible use in this subset is enabling writable CMODE behavior for mv88e6341 port 5.

## Important APIs and Data Structures

- `mv88e6xxx_port_hidden_write()` writes a value through the hidden data port and then issues a hidden-register write command through the hidden control port.
- `mv88e6xxx_port_hidden_wait()` polls the hidden control register busy bit until the operation completes.
- `mv88e6xxx_port_hidden_read()` issues a hidden-register read command, waits for completion, and reads the result from the hidden data port.
- The command encoding uses `MV88E6XXX_PORT_RESERVED_1A_*` constants from `port.h`.

## Control Flow

Hidden writes first write payload data to `MV88E6XXX_PORT_RESERVED_1A_DATA_PORT`, then build a busy/write command containing block, port, and register fields, and finally write it to `MV88E6XXX_PORT_RESERVED_1A_CTRL_PORT`. Hidden reads build a busy/read command, write it to the control port, wait for the busy bit to clear, and read back the data port.

## Dependencies

The file depends on `linux/bitfield.h`, `chip.h`, and `port.h`. It uses normal port register helpers from `port.c`, so it inherits their dependence on `chip->info->port_base_addr` and the generic mv88e6xxx bus accessors.

## Integration Points

`port.c` calls these helpers when applying mv88e6341 hidden-register errata before forcing CMODE. Other driver code can use the exported prototypes in `port.h` for additional errata or diagnostic access.

## Risks

Hidden registers are undocumented or errata-specific, so block, port, and register encodings must be exact. `mv88e6xxx_port_hidden_write()` does not wait for completion itself; callers that require completion must call the wait path or perform a later read/write that ensures readiness. Incorrect access can affect unrelated hidden hardware state.

## Test and Build Signals

Build coverage verifies linkage with `port.h` and `port.c`. Runtime validation requires hardware paths that call hidden access, particularly mv88e6341 port 5 CMODE changes. Timeout or bus errors from `mv88e6xxx_port_wait_bit()` are important negative signals.
