# Research: sources/linux/arch/x86/include/asm/stacktrace.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `stack_info`, `stack_frame`, `stack_frame_ia32`
- Enums: `stack_type`
- Functions/helpers surfaced here: `in_entry_stack`, `show_opcodes`, `show_ip`, `on_stack`
- Notable macros/constants: `_ASM_X86_STACKTRACE_H`, `STACKSLOTS_PER_LINE`

## Control Flow
The header exposes entry points such as `in_entry_stack`, `show_opcodes`, `show_ip` that other x86 code calls as part of its runtime path. Inline helpers like `on_stack` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_STACKTRACE_H`, `STACKSLOTS_PER_LINE` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/uaccess.h`, `linux/ptrace.h`, `asm/cpu_entry_area.h`, `asm/switch_to.h`
- Data/type definitions referenced directly: `stack_info`, `stack_frame`, `stack_frame_ia32`
- Additional ABI markers: `stack_type`

## Integration Points
- Acts as the call boundary for implementation units that provide `in_entry_stack`, `show_opcodes`, `show_ip`.
- Its type layouts are consumed across subsystem boundaries; notable structures include `stack_info`, `stack_frame`, `stack_frame_ia32`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere stacktrace.h is included.
- Link/build signal: providers and callers of `in_entry_stack`, `show_opcodes`, `show_ip` must still agree on prototypes and calling convention.
