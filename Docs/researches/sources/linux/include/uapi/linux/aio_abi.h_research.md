# Research: sources/linux/include/uapi/linux/aio_abi.h

## Purpose
`aio_abi.h` defines the Linux native asynchronous I/O syscall ABI used by `io_setup`, `io_submit`, `io_getevents`, and related syscalls.

## Important APIs/Data Structures
`aio_context_t` identifies an AIO context. Operation codes include `IOCB_CMD_PREAD`, `PWRITE`, `FSYNC`, `FDSYNC`, `POLL`, `NOOP`, `PREADV`, and `PWRITEV`. `struct iocb` describes a submitted request with data cookie, opcode, priority, fd, buffer, byte count, offset, flags, and optional eventfd. `struct io_event` reports completion data, object, result, and secondary result. Flags include `IOCB_FLAG_RESFD` and `IOCB_FLAG_IOPRIO`.

## Control Flow
Userspace creates a context, fills one or more `iocb` records, submits their pointers, and later harvests `io_event` completions. The `aio_data` field round-trips caller context, while `aio_resfd` can signal an eventfd when requested.

## Dependencies
The header includes `linux/types.h`, `linux/fs.h`, `asm/byteorder.h`, and `asm/sigset.h` to share syscall-level types.

## Integration Points
It integrates kernel native AIO with databases, storage tools, and compatibility libraries. Modern applications may use io_uring, but this ABI remains supported.

## Risks
Structure layout is syscall ABI, including padding and endian-dependent fields. Userspace passes pointers to `iocb` records, so lifetime and alignment must be stable until submission completes.

## Test/Build Signals
Signals include syscall ABI compile tests, 32-bit/64-bit layout checks, libaio tests for read/write/vector/poll operations, eventfd completion tests, and invalid opcode/flag negative cases.
