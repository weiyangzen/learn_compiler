# Research: sources/linux/arch/x86/include/asm/user32.h

## Purpose
Defines IA32-compatible ptrace and coredump structures used by x86 kernels to represent 32-bit task register and floating-point state.

## Important APIs/Data Structures
The file provides `struct user_i387_ia32_struct`, `struct user32_fxsr_struct`, `struct user_regs_struct32`, and `struct user32`. Together they model legacy x87/FSAVE state, FXSR/SSE state, 32-bit general registers, and the traditional `struct user` core-dump envelope expected by 32-bit tooling.

## Control Flow
There is no executable logic. The structures determine how compat ptrace and 32-bit core-dump code lay out register blocks, how GDB finds general registers through `u_ar0`, and where FP state pointers and debug registers appear in the serialized image.

## Dependencies
This header is self-contained apart from the fixed-width integer types expected by the including context. It is specifically an IA32 compatibility ABI description.

## Integration Points
Compat ptrace paths and 32-bit coredump generation use these layouts, and 32-bit debuggers or postmortem tools consume them. The comments make clear that this header should also be used for 32-bit coredumps even on 64-bit kernels.

## Risks
As with any exported ABI layout, accidental field changes would break existing debuggers. The mix of legacy FSAVE-style and FXSR-style structures also means callers must know which format a given ptrace or dump interface expects.

## Test/Build Signals
Build signal is limited because the file is mostly structure definitions. Runtime validation comes from compat ptrace register fetch/set operations and successful interpretation of 32-bit coredumps by tooling such as GDB.
