# Research: sources/linux/arch/csky/kernel/probes/decode-insn.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/csky/kernel/probes/decode-insn.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `__CSKY_KERNEL_KPROBES_DECODE_INSN_H`, and `is_insn32`.

## Important APIs/Data Structures
Primary callable surface: `csky_probe_decode_insn`. Important types or declarations: `enum probe_insn`, and `struct arch_probe_insn`. Important constants/macros: `__CSKY_KERNEL_KPROBES_DECODE_INSN_H`, and `is_insn32`. Direct dependencies exposed in the file include `asm/sections.h`, and `asm/kprobes.h`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Header-level dependencies: `asm/sections.h`, and `asm/kprobes.h`.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `__CSKY_KERNEL_KPROBES_DECODE_INSN_H`, and `is_insn32` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled.
