# Research: sources/linux/arch/hexagon/include/asm/ptrace.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/ptrace.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `_ASM_HEXAGON_PTRACE_H`, `current_pt_regs`, and `arch_has_single_step`.

## Important APIs/Data Structures
Primary callable surface: `regs_query_register_offset`. Important types or declarations: `struct pt_regs`. Important constants/macros: `_ASM_HEXAGON_PTRACE_H`, `current_pt_regs`, and `arch_has_single_step`. Direct dependencies exposed in the file include `uapi/asm/ptrace.h`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Header-level dependencies: `uapi/asm/ptrace.h`. Conditional behavior is gated by `CONFIG_HEXAGON_ARCH_VERSION`.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `_ASM_HEXAGON_PTRACE_H`, `current_pt_regs`, and `arch_has_single_step` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area. Important coverage should include configurations gated by `CONFIG_HEXAGON_ARCH_VERSION`.
