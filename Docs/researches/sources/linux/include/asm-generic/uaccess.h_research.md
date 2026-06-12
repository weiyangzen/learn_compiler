# Research: sources/linux/include/asm-generic/uaccess.h

## Purpose
Supplies generic user-memory access primitives for architectures that opt into the common implementation, including `get_user`, `put_user`, copy helpers, clear helpers, and nofault kernel access wrappers.

## Important APIs/Data Structures
Important macros/constants include `__ASM_GENERIC_UACCESS_H`, `__get_user_fn`, `__put_user_fn`, `__get_kernel_nofault`, `__put_kernel_nofault`, `INLINE_COPY_FROM_USER`, `INLINE_COPY_TO_USER`, `__put_user`, `put_user`, `__get_user`, `get_user`. Important callable APIs include `__put_user_fn`, `__put_user_bad`, `__get_user_fn`, `__get_user_bad`.

## Control Flow
When `CONFIG_UACCESS_MEMCPY` is enabled, `__get_user_fn` and `__put_user_fn` dispatch by object size to unaligned loads and stores, while copy helpers delegate to raw user-copy routines. Public `get_user` and `put_user` wrap the unchecked forms with `access_ok`, zeroing, and error handling. Without the memcpy implementation, the header exposes declarations or fallback inline wrappers expected to be supplied by arch code.

## Dependencies
Direct includes are `linux/string.h`, `asm-generic/access_ok.h`, `linux/unaligned.h`, `asm/extable.h`. Configuration-sensitive paths mention `CONFIG_UACCESS_MEMCPY`.

## Integration Points
Used by syscall, ioctl, procfs, filesystem, and driver paths that move scalar values or buffers across the user/kernel boundary.

## Risks
Incorrect access-size handling, missing `access_ok`, or architecture overrides that disagree with these macros can create memory corruption or information leaks. Error-label nofault helpers must preserve the expected exception-table behavior.

## Test/Build Signals
Builds should cover both `CONFIG_UACCESS_MEMCPY` and architecture override modes. Runtime signals include successful user-copy fault injection tests, no KASAN/KMSAN reports, and correct short-copy return values.
