# Research: sources/linux/arch/powerpc/include/asm/signal.h

## Purpose
PowerPC signal-delivery and resume declarations layered on top of the UAPI signal and ptrace register ABI.

## Important APIs/Data Structures
Key callable entry points include `do_notify_resume`, `get_min_sigframe_size_32`, `get_min_sigframe_size_64`, `get_min_sigframe_size`, `get_min_sigframe_size_compat`. Important data structures or enums include `pt_regs`. Important compile-time constants/macros include `_ASM_POWERPC_SIGNAL_H`, `__ARCH_HAS_SA_RESTORER`. Its direct include surface ties it to `uapi/asm/signal.h`, `uapi/asm/ptrace.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `do_notify_resume`, `get_min_sigframe_size_32`, `get_min_sigframe_size_64`, `get_min_sigframe_size`, `get_min_sigframe_size_compat`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `uapi/asm/signal.h`, `uapi/asm/ptrace.h`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `do_notify_resume`, `get_min_sigframe_size_32`, `get_min_sigframe_size_64`, `get_min_sigframe_size`, `get_min_sigframe_size_compat`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `do_notify_resume`, `get_min_sigframe_size_32`, `get_min_sigframe_size_64`, `get_min_sigframe_size`.
