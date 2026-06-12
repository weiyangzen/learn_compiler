# Research: sources/linux/arch/mips/include/asm/mach-ath25/cpu-feature-overrides.h

## Purpose
Atheros AR231x/AR531x SoC specific CPU feature overrides. This file was derived from: include/asm-mips/cpu-features.h. It acts as a board or SoC contract that platform code uses to describe address maps, interrupt bits, and feature wiring.

## Important APIs/Data Structures
The macro surface is anchored by `cpu_has_tlb`, `cpu_has_4kex`, `cpu_has_3k_cache`, `cpu_has_4k_cache`, `cpu_has_sb1_cache`, `cpu_has_fpu`, `cpu_has_32fpr`, `cpu_has_counter`, `cpu_has_ejtag`, `cpu_has_llsc`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `cpu_has_tlb`, `cpu_has_4kex`, `cpu_has_3k_cache`, `cpu_has_4k_cache`, `cpu_has_sb1_cache`, `cpu_has_fpu`, `cpu_has_32fpr`, `cpu_has_counter`.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types. Compile-time variation is controlled by `CONFIG_SOC_AR5312`.

## Integration Points
ATH25 board support and CPU probing code consume these values during early boot and device registration.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 59 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds. Runtime confidence usually depends on platform-specific boot and device initialization succeeding, since many values are hardware-facing.
