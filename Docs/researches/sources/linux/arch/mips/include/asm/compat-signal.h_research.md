# Research: sources/linux/arch/mips/include/asm/compat-signal.h

## Purpose
Declares architecture-specific constants, macros, inline helpers, and interfaces used by MIPS platform code.

## Important APIs/Data Structures
Functions/macros: __copy_conv_sigset_to_user, __copy_conv_sigset_from_user.
Important macros/constants: __ASM_COMPAT_SIGNAL_H.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_COMPAT_SIGNAL_H.

## Dependencies
Direct includes: linux/bug.h, linux/compat.h, linux/compiler.h, asm/signal.h, asm/siginfo.h, linux/uaccess.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Error handling is intentionally hard-fail in places, so malformed firmware data or an unexpected platform match can stop boot completely.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
