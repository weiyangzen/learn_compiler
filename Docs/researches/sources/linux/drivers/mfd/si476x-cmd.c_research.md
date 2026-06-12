# Research: sources/linux/drivers/mfd/si476x-cmd.c

## Purpose
This file implements the command protocol API for Silicon Labs Si476x tuner cores. It packages command bytes, sends them over the core I2C transfer helper, waits for command/status events, parses responses, and exports typed helpers for power, tuning, seeking, RDS, signal-quality, AGC, pinmux, and property operations.

## Important APIs/Data Structures
The private core is `si476x_core_send_command()`, which sends a command plus arguments, waits for CTS, reads the response, and handles chip error status. Exported APIs include `si476x_core_cmd_func_info()`, property get/set, pin configuration commands, AM/FM RSQ and ACF status, RDS status/blockcount, seek/tune commands, phase diversity, power up/down, AGC status, and INTB pin config. `si476x_cmds_vtable` dispatches revision-specific implementations for A10, A20, and A30 chips.

## Control Flow
Most exported helpers build a small argument array, call `si476x_core_send_command()`, and parse response bytes into report structures. Tune and seek helpers go through `si476x_cmd_tune_seek_freq()`, which clears STC, sends the command, waits on the tuning waitqueue, and acknowledges STC via the appropriate RSQ status command. Revision-independent wrappers assert a valid revision and call the vtable slot.

## Dependencies
The file depends on the Si476x core structure, I2C transfer helper, wait queues and atomics initialized by `si476x-i2c.c`, V4L2 RDS block definitions, and unaligned big-endian helpers. It assumes callers use core locking where required by the higher-level Si476x driver.

## Integration Points
`si476x-i2c.c` calls these commands during startup, shutdown, revision probing, pinmux setup, and interrupt/RDS handling. Radio and optional codec children use exported command helpers through the Si476x core API.

## Risks
`si476x_core_cmd_func_info()` fills the info structure even if the command returned an error, because it does not check `err` before parsing. `BUG_ON()` is used for invalid revisions in public wrappers. The core send path logs timeouts but still attempts to read the response. Response parsing is byte-index heavy and differs by firmware revision, so command length mismatches are high risk.

## Test/Build Signals
Build coverage requires the Si476x MFD core and command API. Runtime signals include successful power-up command, FUNC_INFO revision mapping, pinmux command sequence, tune/seek STC completion, RDS FIFO reads, and clean error reporting for chip command failures.
