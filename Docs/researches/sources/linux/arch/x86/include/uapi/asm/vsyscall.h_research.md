# Research: sources/linux/arch/x86/include/uapi/asm/vsyscall.h

## Purpose
Defines the legacy x86 vsyscall numbering and fixed address ABI.

## Important APIs/Data Structures
The local interfaces are `enum vsyscall_num` and `VSYSCALL_ADDR`.

## Control Flow
No code executes here. User runtimes or compatibility code can use the fixed numbering and address constants when dealing with the historical vsyscall page.

## Dependencies
Standalone UAPI header.

## Integration Points
Part of the legacy syscall-acceleration/userspace ABI story on x86, alongside auxvec and vDSO definitions.

## Risks
Though mostly legacy, ABI stability still matters for old binaries or compatibility layers that expect the fixed address and numbering.

## Test/Build Signals
Build signal is header export. Runtime signal is compatibility with binaries or tools that still reason about vsyscall state.
