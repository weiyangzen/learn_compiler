# Research: sources/linux/rust/kernel/uaccess.rs

## Purpose
This file provides safe Rust wrappers for copying data between kernel memory and userspace memory. It models userspace addresses as `UserPtr` and consumes `UserSlice` into single-pass readers and writers to reduce accidental TOCTOU bugs.

## Important APIs/data structures
`UserPtr` wraps a userspace pointer and supports address construction, raw pointer extraction, and wrapping byte addition. `UserSlice` stores a pointer and byte length. `UserSliceReader` supports skipping, cloning, raw and typed reads, partial file-offset reads, reading all bytes, and NUL-terminated string copying. `UserSliceWriter` supports raw slice writes, DMA coherent writes, partial file-offset writes, and typed writes.

## Control flow
Constructing `UserSlice` performs no access checks. Reader methods check bounds before copying; successful reads advance `ptr` and reduce `length`. Typed reads copy into `MaybeUninit<T>` and require `T: FromBytes`. `strcpy_into_buf` limits copying by slice length, calls `strncpy_from_user`, and ensures the returned `CStr` is NUL-terminated. Writer methods check bounds, call `copy_to_user` or `_copy_to_user`, and advance the cursor. DMA writes validate allocation range before copying from coherent memory without forming a normal slice.

## Dependencies
The file depends on allocation traits, DMA `Coherent`, file offsets, `KnownSize`, error constants, C string support, `FromBytes`, `AsBytes`, and Linux `copy_from_user`, `_copy_from_user`, `copy_to_user`, `_copy_to_user`, and `strncpy_from_user` bindings.

## Integration points
Driver, filesystem, ioctl, and sysfs-like Rust code can use `UserSlice` to consume userspace buffers. The file-offset helpers mirror C helpers such as `simple_write_to_buffer` and `simple_read_from_buffer`. The transmute traits define which typed values may safely cross the user/kernel byte boundary.

## Risks
Userspace memory can change concurrently, so all copied data must be validated after reading. Cloning readers or constructing multiple `UserSlice` values for the same address can reintroduce double-fetch bugs. Partial failures may modify destination buffers or userspace memory. Incorrect `AsBytes` implementations can leak padding or kernel pointers.

## Test/build signals
Build requires uaccess, strncpy, DMA, vector spare-capacity, and file-offset support. Tests should cover bounds errors, cursor advancement, partial reads/writes with offsets, typed read/write trait constraints, empty string buffers, and EFAULT behavior.
