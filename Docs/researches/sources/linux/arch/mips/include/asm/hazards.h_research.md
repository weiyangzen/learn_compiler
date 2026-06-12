# Research: sources/linux/arch/mips/include/asm/hazards.h

## Purpose
written by Ralf Baechle <ralf@linux-mips.org>. It sits in performance-sensitive low-level paths where the header content directly shapes generated code.

## Important APIs/Data Structures
Exported entry points include `mips_ihb()`. The macro surface is anchored by `instruction_hazard`, `_ssnop`, `_ehb`, `mtc0_tlbw_hazard`, `mtc0_tlbr_hazard`, `tlbw_use_hazard`, `tlb_read_hazard`, `tlb_probe_hazard`, `irq_enable_hazard`, `irq_disable_hazard`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `mips_ihb()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are `linux/stringify.h`, `asm/compiler.h`. Compile-time variation is controlled by `CONFIG_CPU_MIPSR2`, `CONFIG_CPU_MIPSR5`, `CONFIG_CPU_MIPSR6`, `CONFIG_CPU_CAVIUM_OCTEON`, `CONFIG_CPU_LOONGSON64`, `CONFIG_CPU_MIPSR1`, `CONFIG_MIPS_ALCHEMY`, `CONFIG_CPU_BMIPS`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 422 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
