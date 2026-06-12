# Research: sources/linux/arch/x86/include/uapi/asm/ptrace-abi.h

## Purpose
Defines register index constants and ptrace request numbers for x86 user-visible debugging ABI.

## Important APIs/Data Structures
Important definitions are the 32-bit register indices `EBX`..`SS`, 64-bit byte offsets `R15`..`SS`, `FRAME_SIZE`, and ptrace request numbers such as `PTRACE_GETREGS`, `PTRACE_GETFPXREGS`, `PTRACE_SET_THREAD_AREA`, `PTRACE_SYSEMU`, and `PTRACE_SINGLEBLOCK`.

## Control Flow
Debuggers use these indices and request numbers to address register arrays and invoke ptrace operations. The header itself is purely declarative.

## Dependencies
Includes `linux/types.h`.

## Integration Points
Shared by ptrace userspace and the higher-level `ptrace.h` register-structure definitions.

## Risks
ABI numbering must never drift. Wrong offsets or request codes would immediately break debuggers and tracing tools.

## Test/Build Signals
Build signal is successful debugger/tool compilation. Runtime signal is correct ptrace register access and request dispatch.
