# Research: sources/linux/arch/alpha/include/asm/signal.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `signal.h` for in-kernel consumers.

## Important APIs/Data Structures
- Important data structures: `(anonymous struct), osf_sigaction`.
- Important macros/constants: `_ASMAXP_SIGNAL_H, _NSIG, _NSIG_BPW, _NSIG_WORDS, __ARCH_HAS_KA_RESTORER`.

## Control Flow
- Macro definitions such as `_ASMAXP_SIGNAL_H, _NSIG, _NSIG_BPW, _NSIG_WORDS` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `uapi/asm/signal.h`.
- Includes `asm/sigcontext.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_ASMAXP_SIGNAL_H, _NSIG, _NSIG_BPW`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
