# Research: sources/linux/arch/mips/include/uapi/asm/ptrace.h

## Purpose
Defines the MIPS ptrace userspace ABI: register indices, ptrace request numbers, watchpoint representations, and user-visible register structs. It is the debugging and tracing contract for user register access.

## Important APIs/Data Structures
Key structs: `struct defines`, `struct user_pt_regs`, `struct pt_regs`, `struct mips32_watch_regs`, `struct mips64_watch_regs`, `struct pt_watch_regs`. Key enums: `enum pt_watch_style`. Prominent macros/constants: `FPR_BASE`, `PC`, `CAUSE`, `BADVADDR`, `MMHI`, `MMLO`, `FPC_CSR`, `FPC_EIR`, `DSP_BASE`, `DSP_CONTROL`, `ACX`, `PTRACE_GETREGS`.

## Control Flow
Declarative, but the constants and watch-style enum shape runtime ptrace interactions and debugger decoding logic.

## Dependencies
Direct dependencies: `linux/types.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by debuggers, tracers, crash tools, and kernel ptrace code. It intersects with `reg.h`, watch-register support, and signal-frame layouts.

## Risks
Very high ABI sensitivity. Wrong register numbering or structure layout breaks debugging, checkpointing, and tracing tools.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
