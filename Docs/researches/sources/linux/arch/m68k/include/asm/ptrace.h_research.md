# Research: sources/linux/arch/m68k/include/asm/ptrace.h

## Purpose
Defines ptrace register ABI.

## Important APIs/Data Structures
- Constants/macros: `_M68K_PTRACE_H`, `PS_S`, `PS_M`, `user_mode`, `instruction_pointer`, `profile_pc`, `current_pt_regs`, `current_user_stack_pointer`, `arch_has_single_step`, `arch_has_block_step`

## Control Flow
The header first pulls in `uapi/asm/ptrace.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `uapi/asm/ptrace.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/uapi/asm/ptrace.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `ptrace.h`.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
