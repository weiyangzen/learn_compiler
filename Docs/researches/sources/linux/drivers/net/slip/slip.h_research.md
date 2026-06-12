# Research: sources/linux/drivers/net/slip/slip.h

## Purpose
`slip.h` defines the private state and constants used by the SLIP line-discipline driver. It supplies protocol byte values, default device limits, mode flags, runtime state flags, and the `struct slip` object shared by receive, transmit, ioctl, timer, and netdevice paths in `slip.c`.

## Important APIs/data structures
The key data structure is `struct slip`. It holds the associated `tty_struct`, `net_device`, spinlock, transmit work item, optional CSLIP compressor state, receive and transmit buffers, transmit cursor state, MTU and buffer size, optional SLIP6 bit state, mode and status flags, lease metadata, and optional smart keepalive/outfill timers.

Important constants include `SL_NRUNIT`, `SL_MTU`, SLIP byte values `END`, `ESC`, `ESC_END`, and `ESC_ESC`, state bits `SLF_INUSE`, `SLF_ESCAPE`, `SLF_ERROR`, `SLF_KEEPTEST`, and `SLF_OUTWAIT`, mode bits `SL_MODE_SLIP`, `SL_MODE_CSLIP`, `SL_MODE_SLIP6`, `SL_MODE_CSLIP6`, `SL_MODE_AX25`, and `SL_MODE_ADAPTIVE`, plus the sanity marker `SLIP_MAGIC`.

## Control flow
The header has no executable flow, but it drives compile-time selection. If `CONFIG_INET` and `CONFIG_SLIP_COMPRESSED` are enabled, `SL_INCLUDE_CSLIP` exposes compression fields and makes `SL_MODE_DEFAULT` adaptive; otherwise the default is plain SLIP. If `CONFIG_SLIP_SMART` is enabled, timer fields and keepalive/outfill values are present in `struct slip`.

At runtime, `slip.c` allocates and initializes `struct slip`, sets flags as the TTY discipline opens and closes, fills buffers while receiving, consumes transmit buffer cursors while writing to the TTY, and switches behavior based on `mode`.

## Dependencies
This header depends on the surrounding driver including the appropriate kernel type declarations before use. The optional CSLIP fields require `struct slcompress` when `SL_INCLUDE_CSLIP` is active. Timer fields require `struct timer_list` under smart mode.

The mode definitions must stay aligned with UAPI values and ioctls from `linux/if_slip.h`, because userspace selects modes by numeric flags.

## Integration points
The direct integration point is `slip.c`, which includes this header and treats `struct slip` as its private netdevice state. Indirect integration points include TTY callbacks, netdevice callbacks, CSLIP compression helpers, and private SLIP ioctls that read and write fields declared here.

## Risks
Changing `struct slip` fields affects several asynchronous paths at once: TTY receive, TTY write wakeups, netdevice transmit, timers, hangup, and module unload. Field lifetime and locking expectations are not encoded in the header, so consumers must preserve the established `sl->lock` discipline.

Mode and flag constants are bit-level protocol and ioctl state. Renumbering or reusing values can break userspace expectations, adaptive CSLIP behavior, or SLIP6 framing. Buffer pointer fields are raw allocations, so callers must keep allocation, reallocation, and free paths synchronized.

## Test/build signals
Build signals are successful compilation under combinations of `CONFIG_SLIP_COMPRESSED`, `CONFIG_INET`, `CONFIG_SLIP_MODE_SLIP6`, and `CONFIG_SLIP_SMART`. Runtime validation comes indirectly from `slip.c`: attach a SLIP TTY, transmit and receive packets, switch encapsulation modes, resize MTU, and exercise smart timers when the corresponding fields are compiled in.
