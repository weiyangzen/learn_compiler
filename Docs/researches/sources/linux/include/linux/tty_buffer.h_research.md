# Research: sources/linux/include/linux/tty_buffer.h

## Purpose
This header defines the TTY flip-buffer storage used to queue received characters and per-character flags before delivery to line disciplines.

## Important APIs/data structures
- `struct tty_buffer` stores queue links, character count, flags, commit/read indexes, size, priority, and aligned character/flag data.
- `struct tty_bufhead` tracks active/free buffers, workqueue state, locks, memory usage, priorities, and the current tail buffer.
- Flag constants include `TTY_NORMAL`, `TTY_BREAK`, `TTY_FRAME`, `TTY_PARITY`, and `TTY_OVERRUN`.
- `char_buf_ptr()` and `flag_buf_ptr()` compute pointers into a buffer's packed character and flag arrays.

## Control flow
Receive paths append characters to the active tail buffer, commit data, schedule flip work, and later ldisc receive code drains buffers. Freed buffers can be recycled through the free list.

## Dependencies
The header includes atomic counters, lockless lists, mutexes, and workqueue definitions.

## Integration points
It integrates low-level serial/TTY receive interrupt paths, `tty_flip.h` insertion helpers, `tty_port` buffering, and line-discipline receive callbacks.

## Risks
Pointer arithmetic depends on `size` and alignment. Producers and consumers coordinate through locks, work queues, and commit/read indexes, so ordering bugs can drop or duplicate input. Per-character flags must stay aligned with character bytes.

## Test/build signals
Signals include receive-path stress, parity/frame/break flag propagation, buffer limit enforcement, free-list reuse, and clean behavior under high-rate input.
