# Research: sources/linux/arch/arm64/kernel/module-plts.c

## Purpose
Implements arm64 module Procedure Linkage Table and ADRP-veneer support so relocations can reach out-of-range targets or avoid erratum-sensitive placements.

## Important APIs/Data Structures
Important functions are `get_plt_entry()`, `module_emit_plt_entry()`, `module_emit_veneer_for_adrp()`, `count_plts()`, and `module_frob_arch_sections()`. The main data structures are `struct plt_entry`, `struct mod_plt_sec`, ELF relocation records, and per-module core/init PLT sections.

## Control Flow
The file synthesizes PLT entries as `ADRP + ADD + BR`, deduplicates consecutive equivalent targets, and counts how many PLT or veneer slots a module will need before final relocation. It also analyzes branch relocations and ADRP relocations, including the 843419 erratum case where some ADRP placements require either stronger section alignment or an emitted veneer.

## Dependencies
Depends on ELF relocation metadata, arm64 instruction encode/decode helpers, module loader abstractions, sorting, and CPU capability checks for erratum 843419.

## Integration Points
Used by the arm64 module loader during section preparation and relocation. Ftrace trampolines and normal module call relocations both rely on these PLT sections when branch range is insufficient.

## Risks
PLT counting must match relocation-time emission or later writes will overflow section bounds. The erratum workaround is placement-sensitive and architecture-specific, so incorrect alignment math can create latent runtime faults only on affected CPUs.

## Test/Build Signals
Runtime warnings trigger if PLT entry counts exceed the precomputed maximum. Build signals are the `CONFIG_ARM64_ERRATUM_843419` conditional veneer support and the ELF-section manipulation hooks.
