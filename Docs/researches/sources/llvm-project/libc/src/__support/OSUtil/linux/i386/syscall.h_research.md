# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/i386/syscall.h

## Purpose
This header implements the i386 Linux raw syscall ABI as always-inline `syscall_impl` overloads. It is the architecture-specific bottom layer used by the generic Linux syscall facade.

## Important APIs/Data Structures
Important APIs are the overloaded `syscall_impl` functions for zero through six syscall arguments. They use inline assembly instruction `int $128` and register convention eax for the number and ebx/ecx/edx/esi/edi/ebp for arguments.

## Control Flow
Control flow is direct: each overload binds the syscall number and arguments to fixed registers, emits the kernel transition instruction, and returns the raw long result without errno interpretation.

## Dependencies
Dependencies are visible through includes: libc support headers "src/__support/common.h", "src/__support/macros/config.h".

## Integration Points
Integration point is `linux/syscall.h`, which includes this file when the matching architecture macro is active and wraps the raw result in typed `syscall_impl<R>` and `syscall_checked` helpers.

## Risks
Risks: register constraints must exactly match the kernel ABI; clobber lists must protect compiler assumptions; always-inline behavior matters for callers that cannot tolerate an extra call frame around special syscalls. The six-argument path manipulates the stack and ebp, which is especially sensitive to compiler frame assumptions.

## Test/Build Signals
Build signal is successful inclusion in the relevant support target and focused unit coverage of the public helpers exposed by the header.
