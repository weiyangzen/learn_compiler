# Research: sources/linux/include/linux/tty_flip.h

## Purpose
This header declares and inlines TTY flip-buffer insertion helpers used by drivers to pass received bytes to the line discipline.

## Important APIs/data structures
- Buffer-management APIs include `tty_buffer_set_limit()`, `tty_buffer_space_avail()`, `tty_buffer_request_room()`, `tty_prepare_flip_string()`, and `tty_flip_buffer_push()`.
- Insertion helpers include `__tty_insert_flip_string_flags()`, `tty_insert_flip_string_fixed_flag()`, `tty_insert_flip_string_flags()`, `tty_insert_flip_char()`, and `tty_insert_flip_string()`.
- `tty_ldisc_receive_buf()` hands drained buffers to a line discipline.
- Exclusive buffer lock helpers protect special users.

## Control flow
A receive driver requests space, writes characters and optional flags into the tail buffer, pushes the flip buffer to schedule processing, and the TTY core later invokes the ldisc receive path.

## Dependencies
The header includes `tty_buffer.h` and `tty_port.h`, and forward-declares `struct tty_ldisc`.

## Integration points
It connects serial/console input paths to `tty_port` buffering and line-discipline receive callbacks.

## Risks
Fast inline insertion assumes the tail buffer has room and that flags match character count. Incorrect use can overwrite buffers or lose error status. Push timing affects latency and batching.

## Test/build signals
Signals include successful insertion of normal and flagged bytes, buffer-full handling, ldisc receive delivery, exclusive lock behavior, and sustained high-throughput input without data loss.
