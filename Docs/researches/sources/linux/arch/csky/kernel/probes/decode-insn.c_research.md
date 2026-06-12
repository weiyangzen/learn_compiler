# Research: sources/linux/arch/csky/kernel/probes/decode-insn.c

## Purpose
This implementation file provides the decode-insn.c architecture-specific runtime logic for sources/linux/arch/csky/kernel/probes. The visible entry points center on `csky_probe_decode_insn` and the file uses local macros such as architecture encodings to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `csky_probe_decode_insn`. Important types or declarations: `enum probe_insn`, and `struct arch_probe_insn`. Direct dependencies exposed in the file include `linux/kernel.h`, `linux/kprobes.h`, `linux/module.h`, `linux/kallsyms.h`, `asm/sections.h`, `decode-insn.h`, and `simulate-insn.h`.

## Control Flow
Control flow is relatively direct: the file wires Linux core callbacks into architecture-specific operations, with small helpers handling register encoding, memory ordering, or section placement before returning status to generic code.

## Dependencies
Header-level dependencies: `linux/kernel.h`, `linux/kprobes.h`, `linux/module.h`, `linux/kallsyms.h`, `asm/sections.h`, `decode-insn.h`, and `simulate-insn.h`.

## Integration Points
`sources/linux/arch/csky/kernel/probes/decode-insn.c` integrates upward with generic kernel subsystems through exported routines such as `csky_probe_decode_insn` and downward with architecture support from `linux/kernel.h`, `linux/kprobes.h`, `linux/module.h`, `linux/kallsyms.h`, `asm/sections.h`, and `decode-insn.h`. It is typically selected when the `sources/linux/arch/csky/kernel/probes` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area.
