# Research: sources/linux/arch/parisc/include/asm/compat_ucontext.h

## Purpose
Defines the 32-bit compatibility `ucontext` shape used by compat signal and syscall code on 64-bit PARISC kernels.

## Important APIs/Data Structures
Named structures: `struct compat_ucontext`, `struct compat_sigcontext`.

## Control Flow
Pure data layout header with no algorithmic flow; the important path is that signal setup and restore code interpret the same structure shape.

## Dependencies
Direct include dependencies: `linux/compat.h`.

## Integration Points
Consumed by compat signal handling and user ABI translation paths.

## Risks
ABI layout drift is the main risk: field order, padding, or size changes would break userspace signal frames for compat tasks.

## Test/Build Signals
Signals come from compat-signal build coverage and successful delivery/return of signals in 32-bit user programs on a 64-bit kernel.
