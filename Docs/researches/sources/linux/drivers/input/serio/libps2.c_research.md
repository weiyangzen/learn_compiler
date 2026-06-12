# Research: sources/linux/drivers/input/serio/libps2.c

## Purpose
`libps2.c` is the shared PS/2 protocol helper library used by device drivers such as keyboards, mice, and touchpads. It serializes commands, sends bytes with ACK/NAK handling, receives command responses, and routes ordinary bytes to driver-specific handlers.

## Important APIs/data structures
Exported APIs include `ps2_sendbyte()`, `ps2_begin_command()`, `ps2_end_command()`, `ps2_drain()`, `ps2_is_keyboard_id()`, `__ps2_command()`, `ps2_command()`, `ps2_sliced_command()`, `ps2_init()`, and `ps2_interrupt()`. `struct ps2dev` holds flags, command buffers, waitqueue, serio pointer, mutex, and receive callbacks. Internal flags track ACK waits, command waits, GETID quirks, NAK state, and pass-through bytes.

## Control flow
Command execution pauses serio RX, sends the command byte and optional parameters with retries, resumes RX while waiting for response bytes, then copies response data back to the caller. Interrupts call a pre-receive handler, then either process ACK/NAK, store command response bytes, or pass data to the protocol receive handler. Timeout adjustment shortens waits after first response bytes for reset and get-ID commands.

## Dependencies
The library depends on the serio core, waitqueues, mutexes, KMSAN memory marking, input constants, and optional controller-level serialization via `serio->ps2_cmd_mutex`.

## Integration points
`i8042.c` provides a shared command mutex on its ports, so PS/2 device commands do not collide at the controller. Upper drivers initialize `ps2dev` with device-specific receive callbacks and call `ps2_interrupt()` from their serio interrupt handler.

## Risks
PS/2 devices vary widely in ACK and response behavior; this file includes several compatibility paths for non-ACKing mice, keyboards returning mouse-like IDs, and commands issued during normal operation. Incorrect pre-receive handlers can leave waiters blocked or ordinary data consumed as command data.

## Test/build signals
Build as part of PS/2 input support. Runtime signals include successful ACKed commands, proper wakeup of command waiters, no `-EPROTO` command failures during device probing, and normal input bytes reaching device drivers after initialization.
