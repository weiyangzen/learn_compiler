# Research: sources/linux/tools/arch/mips/include/uapi/asm/errno.h

## Purpose
This UAPI header defines MIPS ABI-compatible errno numbers. It starts from generic base errors and then supplies the MIPS-specific numbering for System V, socket, filesystem, key, robust mutex, and hardware-poison errors.

## Important APIs/Data Structures
- Includes `<asm-generic/errno-base.h>`.
- Defines MIPS-specific errno values such as `ENOMSG = 35`, `EDEADLK = 45`, `ENOSYS = 89`, socket errors in the 95 and 120-151 ranges, and Linux extensions through `EHWPOISON = 168`.
- Defines `EWOULDBLOCK` as `EAGAIN`.
- Defines `EDQUOT` as `1133`, the outlying high value also reflected by `EMAXERRNO` in the wrapper header.

## Control Flow
There is no runtime flow. The file is a preprocessor constant table.

## Dependencies
It depends on generic errno base definitions for the common low-number errors.

## Integration Points
Syscall wrappers, perf trace decoding, strace-like tooling, and any userspace ABI mirror use these constants for MIPS-specific error interpretation.

## Risks
Errno numbers are ABI. Importing generic errno values for entries that MIPS overrides would break compatibility. The high `EDQUOT` value is easy to miss in max-error calculations.

## Test/Build Signals
Signals include successful MIPS UAPI builds, syscall error decoding tests, and checks that wrapper `EMAXERRNO` covers `EDQUOT`.
