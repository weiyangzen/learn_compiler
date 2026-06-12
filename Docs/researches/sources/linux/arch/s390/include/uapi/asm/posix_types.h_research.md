# Research: sources/linux/arch/s390/include/uapi/asm/posix_types.h

## Purpose
Provides s390-specific foundational typedefs used by the generic POSIX type layer. It exists to lock down the exact widths and signedness that userspace-visible kernel ABIs expect on s390.

## Important APIs/data structures
The file defines scalar typedefs such as `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_ino_t`, `__kernel_mode_t`, `__kernel_uid_t`, `__kernel_gid_t`, `__kernel_ptrdiff_t`, and `__kernel_sigset_t`. The legacy `__kernel_old_dev_t` and, for kernel builds, `__kernel_old_uid_t` and `__kernel_old_gid_t` preserve older ABI layouts.

## Control flow
There is no runtime control flow. The preprocessor controls whether old uid/gid typedefs are visible through `__KERNEL__`, then the file hands off to `asm-generic/posix_types.h` for the remainder of the portable definitions.

## Dependencies
Its only direct dependency is `asm-generic/posix_types.h`, but it indirectly shapes many syscalls and structs that embed POSIX scalar types.

## Integration points
Included broadly by arch and generic UAPI headers. Any structure that uses `__kernel_*` types on s390 is downstream of this file.

## Risks
Changing even one typedef width would silently break multiple ABIs. The conditional export of some legacy names means mixed kernel/userspace inclusion assumptions can also become brittle.

## Test/build signals
Primary signal is that all UAPI headers and libc consumers compile cleanly. Runtime confidence comes indirectly from syscall ABI stability and structure layout tests in libc or kernel selftests that exercise affected syscalls.
