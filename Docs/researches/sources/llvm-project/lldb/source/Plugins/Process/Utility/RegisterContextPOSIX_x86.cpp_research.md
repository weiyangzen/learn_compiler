# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_x86.cpp

## Purpose
Implements the shared POSIX x86 register context metadata and register-set logic for i386 and x86_64, including FPR/AVX feature handling.

## Important APIs/data structures
Defines GPR, FPU, and AVX register-number arrays for i386 and x86_64; static contained/invalidate register arrays for subregister relationships; register-set tables; classification helpers; FPR type detection; metadata queries; and YMM/XSTATE conversion helpers.

## Control flow
Construction owns a platform `RegisterInfoInterface` and zeroes FPR/YMM caches. `GetFPRType` probes by attempting `ReadFPR`, preferring XSAVE and falling back to FXSAVE. Register counts and register-set availability include AVX only when XSAVE is available. Metadata and offsets are delegated to the platform provider, while set selection is based on the target machine.

## Dependencies
Depends on the paired header, `RegisterContext_x86.h`, LLDB process/target/thread utilities, data/endian/register-value helpers, and shared x86_64 register-info definitions.

## Integration points
Used by concrete POSIX x86 process plugins across Linux and BSD variants, with platform-specific metadata supplied by the listed `RegisterContext*_{i386,x86_64}` providers.

## Risks
FPR type probing has side effects because it calls `ReadFPR`. Big-endian YMM conversion is unsupported. Register-set indexing assumes AVX is the only extended set and appears last. Invalidation hooks are no-ops in this base.

## Test/build signals
Build signals include static assertions matching register arrays to enum counts. Runtime signals include correct i386/x86_64 register sets, AVX visibility, subregister invalidation behavior, and YMM/XSTATE read/write correctness.
