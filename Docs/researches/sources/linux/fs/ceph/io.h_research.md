# Research: sources/linux/fs/ceph/io.h

## Purpose
- Declares the small CephFS I/O bracketing API used to enter and leave buffered read, buffered write, and direct I/O sections.
- Exposes must-check start functions so callers do not ignore failed lock acquisition.

## Important APIs/Data Structures
- Declares `ceph_start_io_read`, `ceph_end_io_read`, `ceph_start_io_write`, `ceph_end_io_write`, `ceph_start_io_direct`, and `ceph_end_io_direct`.
- Uses `struct inode` by pointer without defining it directly; consumers are expected to include kernel inode definitions through their own context.
- Start functions are annotated `__must_check`, making ignored return values a compiler-visible API misuse.

## Control Flow
- The header has no executable control flow; it defines paired entry and exit contracts.
- Intended use is strict pairing: call a `ceph_start_io_*` function, proceed only on zero return, then call the matching `ceph_end_io_*` after the I/O operation completes.

## Dependencies
- Includes `linux/compiler_attributes.h` for `__must_check`.
- Depends on `io.c` for implementations and on CephFS callers to provide valid `struct inode` objects.

## Integration Points
- Imported by CephFS data-path code that must coordinate direct and buffered I/O mode transitions.
- Encapsulates `io.c` locking details so file, address-space, and direct-I/O call sites can use a stable public helper surface.

## Risks
- The API relies on callers respecting pairing discipline; the type system cannot enforce end-call matching.
- Ignoring a nonzero start return would run I/O without the expected `i_rwsem` and `CEPH_I_ODIRECT` state, which is why `__must_check` is important.
- The header does not document which end function corresponds to which successful start beyond the function names, so wrapper call sites should remain simple.

## Test/Build Signals
- Build signal is successful inclusion from CephFS objects without duplicate prototypes or missing `struct inode` context.
- Static-analysis signal is absence of ignored `ceph_start_io_*` return values.
