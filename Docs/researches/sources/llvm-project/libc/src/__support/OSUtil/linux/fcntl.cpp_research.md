# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/fcntl.cpp

## Purpose
Implements Linux internal `fcntl` with compatibility handling for 32-bit and 64-bit flock commands.

## Important APIs/Data Structures
The defined API is `internal::fcntl(int fd, int cmd, void *arg)`. It uses `struct flock`, `struct flock64`, `struct f_owner_ex`, fcntl command macros, and `ErrorOr<int>`.

## Control Flow
The function selects `SYS_fcntl` or `SYS_fcntl64`. OFD lock commands convert `struct flock` to `flock64`, issue the syscall, and for GET/SET lock copy results back after overflow checks. `F_GETOWN` is implemented through `F_GETOWN_EX`. On `SYS_fcntl64`, legacy `F_GETLK`, `F_SETLK`, and `F_SETLKW` commands are rewritten to their 64-bit variants before the default syscall.

## Dependencies
It depends on `OSUtil/fcntl.h`, errno/fcntl/type headers for locks and owner structures, generic syscall support, common macros, `ErrorOr`, and syscall numbers.

## Integration Points
Linux File support uses `internal::fcntl` to inspect and mutate fd flags, especially append mode in `create_file_from_fd`.

## Risks
Preprocessor check `#if SYS_fcntl` assumes the macro is defined and truthy; unusual headers could require `defined(SYS_fcntl)`. Pointer arguments are cast through `void *` and syscall ABI must match. Overflow checks protect copied lock ranges but only after successful syscall.

## Test/Build Signals
Tests should cover `F_GETFL`, `F_SETFL`, OFD lock get/set/setlkw, `F_GETOWN`, 32-bit `fcntl64` command rewrites, overflow returns, invalid fd errors, and architectures with only one fcntl syscall.
