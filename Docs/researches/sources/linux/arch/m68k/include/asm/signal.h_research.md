# Research: sources/linux/arch/m68k/include/asm/signal.h

## Purpose
Defines signal ABI or helpers.

## Important APIs/Data Structures
- Constants/macros: `_M68K_SIGNAL_H`, `_NSIG`, `_NSIG_BPW`, `_NSIG_WORDS`, `__ARCH_HAS_SA_RESTORER`, `__HAVE_ARCH_SIG_BITOPS`, `sigismember`

## Control Flow
The header first pulls in `uapi/asm/signal.h`, `asm/sigcontext.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `uapi/asm/signal.h`, `asm/sigcontext.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/uapi/asm/signal.h`, `sources/linux/arch/m68k/include/uapi/asm/sigcontext.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `signal.h`, `sigcontext.h`.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
