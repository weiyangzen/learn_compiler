# Research: sources/linux/arch/x86/include/asm/user_64.h

## Purpose
Defines the native x86-64 `struct user` ABI, general-register dump format, and FXSAVE-based floating-point layout used by ptrace and coredumps.

## Important APIs/Data Structures
The file exports `struct user_i387_struct`, `struct user_regs_struct`, and `struct user`. The register struct includes all GPRs plus `fs_base`, `gs_base`, and segment selectors in the coredump-visible order. `struct user` wraps that state with the traditional core metadata and adds `error_code` and `fault_address` fields not present in the 32-bit layout.

## Control Flow
There is no executable logic, but the comments document the same classic coredump flow as the 32-bit version: `UPAGE`, task data, and stack. Ptrace and dump code serialize state according to these structures rather than using raw internal kernel layouts.

## Dependencies
It depends on `asm/types.h` and `asm/page.h`, and on the AMD-defined 64-bit FXSAVE layout semantics described in the comments.

## Integration Points
Native x86-64 ptrace, ELF core-note generation, and postmortem/debugger tooling all consume this ABI. `asm/user.h` selects it on non-32-bit builds.

## Risks
The file is a stable user ABI, so field offsets are effectively immutable. The comments also emphasize that the 64-bit FXSAVE interpretation differs from 32-bit selector:offset pairs, so tooling or kernel code that conflates the two layouts will misread FP state.

## Test/Build Signals
Runtime validation comes from successful x86-64 ptrace register access and debuggers correctly decoding core files, including `fs_base`, `gs_base`, `error_code`, and `fault_address`.
