# Research: sources/linux/include/linux/uaccess.h

## Purpose
This header defines generic user-access helpers for safely copying, probing, and reading/writing data across the kernel/userspace boundary.

## Important APIs/data structures
- Copy helpers include raw/inatomic and checked `copy_from_user()`, `copy_to_user()`, `__copy_from_user()`, `__copy_to_user()`, and zero-padding variants.
- Scalar access macros include `get_user()`, `put_user()`, unsafe user access helpers, and kernel nofault access macros.
- Page-fault control helpers include `pagefault_disable()`, `pagefault_enable()`, `pagefault_disabled()`, and a cleanup guard.
- Compatibility helpers include `copy_struct_from_user()` and `copy_struct_to_user()` for extensible syscall structs.
- Other helpers cover user pointer untagging/masking, access begin/end, subpage probing, zeroed-user checks, string duplication, memory duplication, and hardened usercopy checks.

## Control flow
Callers validate or begin user access, optionally disable page faults, perform instrumented and object-size-checked copies through architecture raw-copy primitives, handle residual byte counts or errors, and restore access/page-fault state. Struct-copy helpers compare user and kernel sizes, zero-fill or reject incompatible trailing data, and copy only the interoperable portion.

## Dependencies
The header includes cleanup, fault-injection, instrumentation, min/max, nospec, scheduler, usercopy-size checking, and architecture `asm/uaccess.h` primitives.

## Integration points
It is used by syscall implementations, ioctl handlers, proc/sysfs/debugfs file operations, networking, filesystems, and any kernel code that accesses `__user` memory.

## Risks
User pointers are untrusted and can fault, race, or change between checks. Missing object-size checks or wrong copy direction can become security bugs. Residual counts must be handled correctly. Fault-disabled and unsafe access sections must be tightly scoped.

## Test/build signals
Signals include architecture builds, hardened usercopy and fault-injection testing, syscall/ioctl struct compatibility tests, copy fault handling, KASAN/KMSAN instrumentation, and no unsafe access leaks across error paths.
