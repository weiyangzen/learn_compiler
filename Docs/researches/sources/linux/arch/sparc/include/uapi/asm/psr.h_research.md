# Research: sources/linux/arch/sparc/include/uapi/asm/psr.h

## Purpose
Defines the SPARC V8 Processor Status Register bit layout and helper masks for userspace-visible interfaces.

## Important APIs/Data Structures
- Bit masks include `PSR_CWP`, `PSR_ET`, `PSR_PS`, `PSR_S`, `PSR_PIL`, `PSR_EF`, `PSR_EC`, `PSR_SYSCALL`, `PSR_LE`, and `PSR_ICC` condition-code bits.
- Shift and masked constants `PSR_VERS_SHIFT`, `PSR_IMPL_SHIFT`, and implementation identifiers `PSR_IMPL_TI` and `PSR_IMPL_LEON` are also exported.

## Control Flow
No executable flow. These constants are used to inspect or compose PSR values in ptrace, signal, compatibility, and low-level tooling contexts.

## Dependencies
Self-contained macro header.

## Integration Points
Referenced by 32-bit ptrace layouts and by compatibility translation code such as `psrcompat.h`.

## Risks
Bit definitions must exactly match the architectural PSR layout. User-visible debugging/tracing and compatibility code rely on the exact masks.

## Test/Build Signals
Build signal is broad compile use in ptrace/trap-related code.
