# Research: sources/linux/include/linux/sockptr.h

## Purpose
This header introduces `sockptr_t`, a small tagged pointer abstraction for socket option and related code paths that need to accept either kernel memory or userspace memory through one API.

## Important APIs/data structures
`sockptr_t` stores either `kernel` or `user` and an `is_kernel` bit. Constructors are `KERNEL_SOCKPTR()` and `USER_SOCKPTR()`. Copy helpers include `copy_from_sockptr_offset()`, deprecated `copy_from_sockptr()`, `copy_safe_from_sockptr()`, `copy_struct_from_sockptr()`, `copy_to_sockptr_offset()`, and `copy_to_sockptr()`. Allocation/string helpers include `memdup_sockptr()`, `memdup_sockptr_nul()`, `strncpy_from_sockptr()`, and `check_zeroed_sockptr()`.

## Control flow
Each helper branches on `sockptr_is_kernel()`. User pointers use `copy_from_user()`, `copy_to_user()`, `copy_struct_from_user()`, `strncpy_from_user()`, or `check_zeroed_user()`. Kernel pointers use `memcpy()`, `memset()`, `memchr_inv()`, and direct length checks. Safe struct copies reject undersized option data and reject nonzero trailing bytes when a kernel source is larger than the target.

## Dependencies
It depends on slab allocation, user access helpers, error codes, and allocation-hook macros.

## Integration points
Socket option implementations use this abstraction to share logic between syscall-originated userspace buffers and in-kernel callers.

## Risks
The deprecated `copy_from_sockptr()` is unsafe unless the caller has already validated user-supplied length. Pointer arithmetic on `void *` follows kernel C extensions. Callers must handle `ERR_PTR()` results from duplication helpers.

## Test/build signals
Build signals are inclusion in socket option code with sparse/user-pointer annotations intact. Runtime signals include correct `-EINVAL`, `-EFAULT`, and `-E2BIG` behavior for malformed option lengths.
