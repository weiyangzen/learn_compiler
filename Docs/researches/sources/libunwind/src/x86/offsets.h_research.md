# Research: sources/libunwind/src/x86/offsets.h

## Purpose
This header publishes architecture- and OS-specific offset constants that let unwind code map raw signal or context structures for `x86`.

## Important APIs/Data Structures
Notable macros: `LINUX_UC_FLAGS_OFF`, `LINUX_UC_LINK_OFF`, `LINUX_UC_STACK_OFF`, `LINUX_UC_MCONTEXT_OFF`, `LINUX_UC_SIGMASK_OFF`, `LINUX_UC_FPREGS_MEM_OFF`, `LINUX_SC_GS_OFF`, and `LINUX_SC_GSH_OFF`. Key data structures visible here: `ucontext_t`, and `sigcontext`.

## Control Flow
Most logic here is compile-time: macros, declarations, and inline helpers shape how sibling source files bind symbols and interpret target state.

## Dependencies
OS ABI structures and signal machinery are part of the contract.

## Integration Points
Signal and context structures tie the code to kernel or libc ABI layouts.

## Risks
Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly.

## Test/Build Signals
These files participate in keeping generated offset headers synchronized with the target ABI.
