# Research: sources/linux/drivers/media/dvb-core/dvb_ringbuffer.c

## Purpose

This file implements the DVB core circular buffer utility. It provides byte-stream read/write helpers for kernel and userspace buffers, wait-queue and spinlock-aware flushing, and packet-oriented helpers that store variable-length packets inside the same circular buffer.

## Important APIs/data structures

- The central data structure is `struct dvb_ringbuffer`, defined in the public header and initialized with external storage by `dvb_ringbuffer_init()`.
- Byte-buffer APIs include `dvb_ringbuffer_empty()`, `dvb_ringbuffer_free()`, `dvb_ringbuffer_avail()`, `dvb_ringbuffer_flush()`, `dvb_ringbuffer_reset()`, `dvb_ringbuffer_read_user()`, `dvb_ringbuffer_read()`, `dvb_ringbuffer_write()`, and `dvb_ringbuffer_write_user()`.
- Packet APIs include `dvb_ringbuffer_pkt_write()`, `dvb_ringbuffer_pkt_read_user()`, `dvb_ringbuffer_pkt_read()`, `dvb_ringbuffer_pkt_dispose()`, and `dvb_ringbuffer_pkt_next()`.
- Packet records use a two-byte length plus one-byte status header, with `PKT_READY` and `PKT_DISPOSED` states.

## Control flow

Initialization sets read/write positions to zero, records storage and size, clears error state, initializes the wait queue, and initializes the spinlock. Free/available checks compute circular distance between `pread` and `pwrite`, using acquire/release barriers or `READ_ONCE()` to preserve producer/consumer ordering.

Byte reads and writes split operations at the end of the ring, copy the first segment, wrap to offset zero when needed, copy the remaining segment, and publish the updated pointer with `smp_store_release()`. User variants use `copy_to_user()` or `copy_from_user()` and return `-EFAULT` or partial written length depending on the operation.

Packet writes prepend length/status header bytes, write payload bytes, and roll back `pwrite` if the payload write reports a negative status. Packet reads do not advance `pread`; they copy from a packet index plus payload offset. Packet disposal marks a packet disposed, then advances `pread` over contiguous disposed packets at the front. Packet iteration walks from either current `pread` or the supplied packet index to find the next `PKT_READY` packet.

## Dependencies

The file depends on Linux kernel memory/string/usercopy helpers, wait queues, spinlocks through the public ringbuffer structure, and macros from `media/dvb_ringbuffer.h` such as `DVB_RINGBUFFER_WRITE_BYTE`, `DVB_RINGBUFFER_PEEK`, `DVB_RINGBUFFER_SKIP`, and `DVB_RINGBUFFER_PKTHDRSIZE`.

## Integration points

`dvb_ca_en50221.c` uses the packet APIs to queue incoming CAM link fragments and dispose fragments after userspace reads. Other DVB components can use byte APIs for producer/consumer buffering. Exported symbols make the utility available across DVB core and driver modules.

## Risks

The functions assume callers have allocated valid backing storage and have checked available/free space where needed; most write paths do not independently reject overflow. Packet helper return types sometimes use `size_t` indexes but return `-1` as a sentinel, requiring callers to compare carefully. `dvb_ringbuffer_write_user()` returns a partial length on copy fault rather than `-EFAULT`, so callers must interpret it correctly. Correct memory-barrier pairing depends on using the provided APIs rather than directly mutating `pread`/`pwrite`.

## Test/build signals

Build signals are successful compilation and exported symbol resolution for DVB users. Unit-level tests should cover empty/full/free/avail behavior, wraparound reads and writes, user-copy failure handling where injectable, flush/reset, packet write/read across wrap boundaries, packet disposal cleanup, and `pkt_next()` iteration over ready and disposed packets. Integration signals include CA reads preserving fragment order and no buffer corruption under concurrent producer/consumer access with caller-provided locking.
