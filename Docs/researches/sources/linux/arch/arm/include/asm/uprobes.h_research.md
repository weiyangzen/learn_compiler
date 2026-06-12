# Research: sources/linux/arch/arm/include/asm/uprobes.h

## Purpose
This header defines ARM architecture support for `uprobes`. In this slice it acts as a contract file: it groups ARM-specific constants, inline helpers, declarations, or lightweight data-structure definitions that other ARM code includes to implement the subsystem.

## Important APIs/Data Structures
Important interfaces declared or encoded here include `_ASM_UPROBES_H`, `MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`, `UPROBE_SWBP_ARM_INSN`, `UPROBE_SS_ARM_INSN`, `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE`. Compile-time constants/macros such as `_ASM_UPROBES_H`, `MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`, `UPROBE_SWBP_ARM_INSN`, `UPROBE_SS_ARM_INSN`, `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE` and any additional labels or exports none in this file are the main data-bearing surface from this file.

## Control Flow
This file is mainly declarative. The only local control structure is preprocessor branching through `#ifndef _ASM_UPROBES_H`, and downstream runtime flow is determined by whatever code expands these constants or macros.

## Dependencies
Direct header dependencies are `<asm/probes.h>`, `<asm/opcodes.h>`. Preprocessor conditions `#ifndef _ASM_UPROBES_H` show additional build-time dependencies on configuration or architecture mode.

## Integration Points
This file integrates with the rest of ARM support by providing interfaces like none in this file and compile-time constants included by other source files. Its impact is usually architectural rather than standalone: the downstream behavior shows up where higher-level MM, trap, SMP, signal, VFP, or vDSO code expands it.

## Risks
Key risks here come from architecture-specific constants and inline behavior. Changes to `_ASM_UPROBES_H`, `MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`, `UPROBE_SWBP_ARM_INSN`, `UPROBE_SS_ARM_INSN`, `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE` or none in this file can cause subtle ABI, MMU, trap, or CPU-mode regressions, and preprocessor gating via `#ifndef _ASM_UPROBES_H` increases the chance that rare configurations behave differently from the common build.

## Test/Build Signals
Test and build coverage is mostly indirect: this file is validated when dependent ARM code compiles and when runtime paths using `_ASM_UPROBES_H`, `MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`, `UPROBE_SWBP_ARM_INSN`, `UPROBE_SS_ARM_INSN`, `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE` behave correctly under the relevant configuration matrix. Sparse coverage is likely for rarely enabled conditional branches.
