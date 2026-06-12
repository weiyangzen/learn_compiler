# Research: sources/linux/io_uring/openclose.h

## Purpose
Declares the io_uring open, close, pipe, and fixed-fd installation interface used by operation dispatch and neighboring registered-resource code.

## Important APIs/Data Structures
Exports prep/issue pairs for `OPENAT`, `OPENAT2`, `CLOSE`, `PIPE`, and fixed-fd installation. Also declares `__io_close_fixed` for removing a fixed-file slot by offset, `io_open_cleanup` for delayed pathname cleanup, and `io_openat_bpf_populate` for BPF filtering.

## Control Flow
The header establishes the standard io_uring operation lifecycle: `*_prep()` validates SQE fields and captures request state, issue functions execute in either nonblocking or async context, and cleanup is invoked when prep allocated delayed filename state.

## Dependencies
Includes `bpf_filter.h` and relies on core types such as `struct io_ring_ctx`, `struct io_kiocb`, `struct io_uring_sqe`, and `struct io_uring_bpf_ctx` from the surrounding io_uring headers.

## Integration Points
Used by the central opcode table and by resource code that needs fixed-file close/removal. BPF restriction/filter code consumes the open metadata populated by the declared helper.

## Risks
Prototype drift here can break dispatch wiring or cleanup callbacks even when implementation still compiles locally. `__io_close_fixed` exposes low-level fixed-table mutation, so callers must hold or request the correct submit-lock handling through issue flags.

## Test/Build Signals
Successful build confirms all declared functions are implemented and visible. Functional signals come from open/close/pipe io_uring tests, especially fixed-file installation and cleanup paths.
