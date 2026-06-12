# Research: sources/gcc/libssp/ssp/unistd.h

## Purpose
Adds fortify-style inline wrappers for selected unistd APIs whose destination buffers can be size-checked before calling libc.

## Important APIs/data structures
- Replaces `read`, `readlink`, and `getcwd`.
- Uses alias declarations `__read_alias`, `__readlink_alias`, and `__getcwd_alias` created with `__SSP_REDIRECT`.
- Relies on `__ssp_bos0` and `__ssp_bos` plus `__chk_fail()`.

## Control flow
Each inline wrapper checks whether the compiler knows the destination object size and whether the requested byte count exceeds that bound. If so, it aborts immediately via `__chk_fail()`. Otherwise it forwards unchanged arguments to the aliased libc function. `read` uses `__ssp_bos0` because the buffer is treated as raw bytes, while `readlink` and `getcwd` use `__ssp_bos` for string-like outputs.

## Dependencies
Depends on `ssp.h`, `include_next <unistd.h>`, GCC object-size intrinsics, and the shared fail routine from `ssp.c`.

## Integration points
Unlike the string and stdio shim headers, this file does not require dedicated `*-chk.c` backends; the checks happen inline and then jump straight to libc aliases. It extends the same fortify model to POSIX I/O-style functions.

## Risks
The wrappers only protect calls where the compiler can infer buffer bounds. They also assume the provided byte-count parameters are the relevant safety limits, which is accurate for these APIs but still leaves semantic issues like invalid file descriptors or symlink races entirely to libc.

## Test/build signals
Successful preprocessing should expose the wrappers only when `__SSP_FORTIFY_LEVEL > 0`. Useful runtime tests include oversized `read`/`readlink`/`getcwd` requests into fixed-size buffers aborting before the syscall boundary and in-bounds calls behaving identically to libc.
