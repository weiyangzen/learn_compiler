# Research: sources/linux/arch/csky/lib/error-inject.c

## Purpose
This implementation file provides the error-inject.c architecture-specific runtime logic for sources/linux/arch/csky/lib. The visible entry points center on `override_function_with_return`, and `NOKPROBE_SYMBOL` and the file uses local macros such as architecture encodings to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `override_function_with_return`, and `NOKPROBE_SYMBOL`. Important types or declarations: `struct pt_regs`. Direct dependencies exposed in the file include `linux/error-injection.h`, and `linux/kprobes.h`.

## Control Flow
Control flow is relatively direct: the file wires Linux core callbacks into architecture-specific operations, with small helpers handling register encoding, memory ordering, or section placement before returning status to generic code.

## Dependencies
Header-level dependencies: `linux/error-injection.h`, and `linux/kprobes.h`.

## Integration Points
`sources/linux/arch/csky/lib/error-inject.c` integrates upward with generic kernel subsystems through exported routines such as `override_function_with_return`, and `NOKPROBE_SYMBOL` and downward with architecture support from `linux/error-injection.h`, and `linux/kprobes.h`. It is typically selected when the `sources/linux/arch/csky/lib` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled.
