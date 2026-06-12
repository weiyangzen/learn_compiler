# Research: sources/linux/tools/arch/parisc/include/uapi/asm/errno.h

## Purpose
This UAPI header defines PA-RISC errno numbers, preserving HPUX-compatible ranges while adding Linux-specific errors.

## Important APIs/Data Structures
- Includes `<asm-generic/errno-base.h>`.
- Defines early PA-RISC values such as `ENOMSG = 35`, `EDEADLK = 45`, and `EILSEQ = 47`.
- Adds Linux-only errors in the 160-187 range and socket/network errors in the 216-249 range.
- Defines aliases such as `EDEADLOCK EDEADLK`, `EREFUSED ECONNREFUSED`, `EWOULDBLOCK EAGAIN`, and `ECANCELED ECANCELLED`.
- Ends with robust mutex, rfkill, and hardware poison errors through `EHWPOISON = 257`.

## Control Flow
There is no runtime flow. The file is a numeric ABI table.

## Dependencies
It depends on generic errno base constants.

## Integration Points
Syscall return decoding, trace/perf tooling, and UAPI consumers need these values for PA-RISC-specific error names.

## Risks
The values intentionally differ from generic Linux on several entries. Accidentally using generic errno headers would break PA-RISC ABI compatibility. Alias spellings also matter for source compatibility.

## Test/Build Signals
Signals include successful PA-RISC UAPI builds and tests that decode representative errno values from each PA-RISC range.
