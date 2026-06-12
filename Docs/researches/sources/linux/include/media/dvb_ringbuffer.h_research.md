# Research: sources/linux/include/media/dvb_ringbuffer.h

## Purpose
This header defines the DVB ringbuffer helper used by demux, CA, and related DVB code for byte streams and packetized data. It provides state, locking, wait queues, read/write helpers, and packet helpers.

## Important APIs/Data Structures
- `struct dvb_ringbuffer` stores data pointer, size, read/write positions, error status, wait queue, and spinlock.
- `DVB_RINGBUFFER_PKTHDRSIZE` defines the three-byte packet header size for packetized mode.
- Core helpers include init, empty/free/avail queries, reset, flush, and flush-with-spinlock-wakeup.
- Macros `DVB_RINGBUFFER_PEEK`, `DVB_RINGBUFFER_SKIP`, and `DVB_RINGBUFFER_WRITE_BYTE` perform direct pointer operations.
- Read/write helpers handle kernel and userspace buffers, while packet helpers write, read, dispose, and iterate packetized records.

## Control Flow
Producers initialize a buffer, write bytes or packets, update `pwrite`, and wake waiters as appropriate. Consumers check availability, read or peek data, advance `pread`, and handle wraparound modulo buffer size. Packet mode stores length-prefixed records and lets consumers iterate with `pkt_next()` before disposing.

## Dependencies
The header includes spinlock and wait queue kernel headers and uses user-pointer annotations for userspace copy helpers.

## Integration Points
`dmxdev.h` embeds ringbuffers for demux filters and DVR output. CA interfaces and other DVB subsystems can use the same helper for asynchronous byte or packet delivery.

## Risks
The direct macros do not perform bounds or locking by themselves, so callers must hold the correct lock and ensure space/data availability. Packet length is limited by the header format. Userspace helpers can fail with `-EFAULT`. Error signaling through `rbuf->error` is a convention managed by clients.

## Test/Build Signals
Tests should cover wraparound reads/writes, empty/full calculations, reset/flush behavior, user-copy error paths, packet write/read/dispose/next iteration, and concurrent producer/consumer locking in embedding subsystems.
