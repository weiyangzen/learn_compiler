# Research: sources/linux/arch/powerpc/include/asm/uprobes.h

## Purpose
PowerPC uprobe instruction container and single-step slot sizing definitions. The header comment frames it as User-space Probes (UProbes) for powerpc Adapted from the x86 port by Ananth N Mavinakayanahalli <ananth@in.ibm.com> The following alias is needed for reference from arch-agnostic code.

## Important APIs/Data Structures
Important data structures or enums include `arch_uprobe`, `arch_uprobe_task`. Important compile-time constants/macros include `_ASM_UPROBES_H`, `MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`, `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE`. Its direct include surface ties it to `linux/notifier.h`, `asm/probes.h`.

## Control Flow
This header is primarily declarative, so it influences control flow by constraining how callers encode state, choose architecture branches, and sequence follow-on low-level operations.

## Dependencies
Direct include dependencies are `linux/notifier.h`, `asm/probes.h`.

## Integration Points
The header integrates through the architecture subsystems that include it for constants, inline helpers, or ABI layout rather than through a standalone implementation file.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
