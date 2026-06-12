# Research: sources/linux/arch/csky/include/asm/uprobes.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through __ASM_CSKY_UPROBES_H, MAX_UINSN_BYTES, UPROBE_SWBP_INSN, UPROBE_SWBP_INSN_SIZE, UPROBE_XOL_SLOT_BYTES. The header comment states: SPDX-License-Identifier: GPL-2.0-only.

## Important APIs/Data Structures
Structures or typed state: arch_uprobe_task, arch_uprobe, arch_probe_insn, pt_regs. Notable macros/constants: __ASM_CSKY_UPROBES_H, MAX_UINSN_BYTES, UPROBE_SWBP_INSN, UPROBE_SWBP_INSN_SIZE, UPROBE_XOL_SLOT_BYTES. Direct header dependencies start with: asm/probes.h.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
The file directly includes asm/probes.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
The header sits in the middle of the architecture include graph and is meant to be pulled indirectly by kernel core code as well as directly by arch-specific .c/.S files.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
