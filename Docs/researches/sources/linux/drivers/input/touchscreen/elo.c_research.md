# Research: sources/linux/drivers/input/touchscreen/elo.c

## Purpose

This file implements a serio/RS-232 driver for multiple Elo serial touchscreen protocols. It supports the 10-byte standard protocol, legacy 6-byte/4-byte protocols, and a 3-byte protocol, configuring input ranges and decoding serial packets accordingly.

## Important APIs/Data Structures

- `struct elo` stores input/serio pointers, command mutex, command completion, protocol ID, packet index, expected packet type, checksum, data/response buffers, and physical path.
- `elo_process_data_10()`, `elo_process_data_6()`, and `elo_process_data_3()` decode protocol-specific byte streams.
- `elo_command_10()` sends a framed 10-byte command and waits for ACK/response packets.
- `elo_setup_10()` queries controller identity and configures ranges/features.
- `elo_interrupt()` dispatches incoming bytes by `serio->id.id`.

## Control Flow

Connect allocates state/input, initializes common RS-232 metadata and BTN_TOUCH, opens the serio port, then configures input axes based on protocol ID. For ID 0, it sends the Elo ID command, waits for a response/ACK sequence through the normal receive path, stores firmware version, and configures pressure if supported. For IDs 1 and 2, it configures 6-byte or 4-byte coordinate ranges; for ID 3, it configures 8-bit ranges. Runtime interrupt handling feeds each byte into the protocol decoder. The 10-byte decoder validates lead byte, checksum, and expected packet before reporting touch packets or completing command responses. Legacy decoders validate high-bit marker patterns and report position, pressure, and touch state as available. Disconnect unregisters input, closes serio, clears drvdata, and frees state.

## Dependencies

- Serio subsystem with protocol `SERIO_ELO`.
- Input core and completion/mutex helpers.
- ASCII `toupper()` for expected 10-byte response matching.

## Integration Points

- Userspace/platform selects the protocol variant through the serio ID.
- The 10-byte command path shares the receive decoder with touch reporting and uses `expected_packet` to distinguish command responses.
- Input ranges and pressure capability vary by protocol/controller response.

## Risks

- Command mode depends on receiving serial responses within one second; failure aborts 10-byte setup.
- The receive path multiplexes command responses and touch packets, so unexpected packets can disrupt setup.
- Legacy packet resynchronization is limited to marker-byte checks.
- The connect comment mentions Gunze, but the code binds Elo protocols; this is documentation drift rather than behavior.

## Test/Build Signals

- Build signal: `module_serio_driver(elo_drv)` registers the driver.
- Probe/setup signal: 10-byte devices should answer the ID command and log controller information.
- Runtime signal: protocol-specific packets should emit ABS_X/ABS_Y, optional ABS_PRESSURE, and BTN_TOUCH.
- Disconnect signal: input reference handling should permit safe unregister before freeing state.
