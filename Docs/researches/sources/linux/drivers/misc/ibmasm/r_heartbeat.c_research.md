# Research: sources/linux/drivers/misc/ibmasm/r_heartbeat.c

## Purpose
Implements reverse heartbeat support, where userspace asks the driver to periodically send a dot-command heartbeat from the OS to the service processor.

## Important APIs/Data Structures
Public functions are `ibmasm_init_reverse_heartbeat()`, `ibmasm_start_reverse_heartbeat()`, and `ibmasm_stop_reverse_heartbeat()`. It uses `struct reverse_heartbeat`, `struct command`, and a static packed dot command for protocol command `4.3.6` with type `sp_read`.

## Control Flow
Initialization sets up the wait queue and clears `stopped`. Starting allocates one command, then loops until three command failures occur. Each iteration copies the static reverse-heartbeat command into the buffer, marks it pending, executes it, waits for a normal timeout, increments failure count if incomplete, then sleeps up to `REVERSE_HEARTBEAT_TIMEOUT` seconds or until stopped. Signals or explicit stop return `-EINTR`; three failures return the default positive result. Stop sets `stopped` and wakes the wait queue.

## Dependencies
Depends on command execution from `command.c`, dot-command definitions, wait queues, signal checking, and service-processor state from `ibmasm.h`.

## Integration Points
`ibmasmfs.c` exposes this through the `reverse_heartbeat` file: read starts the loop and write stops it.

## Risks
The success/failure return convention is unusual: repeated failures return `1`, while interruption returns `-EINTR`. The same command object is reused across loop iterations, relying on sequential command execution and status reset. A blocked reader owns the loop until stop, signal, or failures.

## Test/Build Signals
Runtime signals include `reverse_heartbeat` file reads blocking and periodically sending commands, writes waking the reader, and failures after three missed responses.
