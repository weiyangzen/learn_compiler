# Research: sources/linux/arch/mips/include/uapi/asm/unistd.h

## Purpose
Selects the MIPS syscall number table for the active ABI and establishes the ABI-specific `__NR_Linux` base offset used by the generated syscall headers.

## Important APIs/Data Structures
Important definitions are `__NR_Linux` and the conditional inclusion of `asm/unistd_o32.h`, `asm/unistd_n64.h`, or `asm/unistd_n32.h` depending on `_MIPS_SIM`.

## Control Flow
At compile time the header branches by ABI, assigns the proper syscall-number base, and includes the matching generated syscall-number list so user space sees the correct namespace.

## Dependencies
Depends on `asm/sgidefs.h` and the generated ABI-specific syscall tables. It is tightly coupled to the MIPS syscall dispatch layer and libc syscall wrappers.

## Integration Points
Used throughout userspace, libc, strace-like tools, seccomp filters, and any kernel/userspace compatibility layer that needs the exact syscall numbering for O32, N32, or N64.

## Risks
Wrong table selection yields silent ABI mismatch rather than a clean build failure. The `__NR_Linux` base values are part of the fundamental userspace contract and cannot move.

## Test/Build Signals
Build signal is successful inclusion under each ABI configuration. Runtime validation comes from syscall smoke tests, libc wrappers, and tracing tools that decode syscall numbers correctly.
