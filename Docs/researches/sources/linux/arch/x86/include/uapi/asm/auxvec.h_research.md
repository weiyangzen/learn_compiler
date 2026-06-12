# Research: sources/linux/arch/x86/include/uapi/asm/auxvec.h

## Purpose
Declares x86-specific ELF auxiliary vector keys used by userspace during process startup.

## Important APIs/Data Structures
The interface is the pair of constants `AT_SYSINFO` and `AT_SYSINFO_EHDR`.

## Control Flow
No local control flow. The kernel places these keys into the aux vector, and libc or runtime loaders inspect them to discover fast syscall or vDSO entry information.

## Dependencies
Standalone UAPI header that complements generic auxvec definitions and the x86 vDSO/vsyscall setup code.

## Integration Points
Links process startup ABI with x86 userspace runtime initialization, especially vDSO discovery and any legacy sysinfo entry use.

## Risks
Changing these numeric tags would break userspace ABI. Misuse mainly manifests as loader/runtime inability to find optimized entry points.

## Test/Build Signals
Build signal is exported-header availability. Runtime signal is successful vDSO discovery and process startup behavior in libc.
