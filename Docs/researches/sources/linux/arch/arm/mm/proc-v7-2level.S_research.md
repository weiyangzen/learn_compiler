# Research: sources/linux/arch/arm/mm/proc-v7-2level.S

## Purpose
Defines the generic ARMv7 short-descriptor MMU helpers for context switching, PTE programming, and TTBR/attribute constants used by the wider ARMv7 processor-support code.

## Important APIs/Data Structures
- `cpu_v7_switch_mm` and `cpu_v7_set_pte_ext`.
- TTBR flag constants `TTB_FLAGS_UP`, `TTB_FLAGS_SMP`, and matching PMD flags.
- Memory-attribute constants `PRRR` and `NMRR`.
- Macro `v7_ttb_setup` and control template `v7_crval`.

## Control Flow
- `cpu_v7_switch_mm()` extracts `mm->context.id`, folds in SMP or UP TTBR attribute bits, optionally preserves PID bits in `CONTEXTIDR`, writes the context ID, then loads TTBR0 with barriers around the operation.
- `cpu_v7_set_pte_ext()` stores the Linux PTE, derives the hardware PTE encoding from Linux permission and memory-type bits, writes the hardware copy at the +2048 offset, and flushes the PTE line on UP builds.
- `v7_ttb_setup` is expanded elsewhere to initialize TTBR0/TTBR1 and TTBCR during boot.

## Dependencies
- Requires ARMv7 short-descriptor page-table bit definitions and alternative SMP/UP patching support.
- Uses the shared `mmid` macro from `proc-macros.S`.

## Integration Points
- Consumed by higher-level ARMv7 processor shells rather than standing alone as a full processor implementation.
- Directly influences permission and cacheability semantics for all short-descriptor ARMv7 MMU users.

## Risks
- The hardware PTE derivation is bit-sensitive; a small mistake changes access permissions or executability for all ARMv7 short-descriptor mappings.
- Context-switch ordering depends on the barriers and erratum hooks being exactly right.

## Test/Build Signals
- Build/runtime behavior varies with `CONFIG_MMU`, `CONFIG_PID_IN_CONTEXTIDR`, `CONFIG_ARM_ERRATA_754322`, and SMP alternatives.
- Practical validation is stable ARMv7 MMU operation, especially permission faults and ASID/context switching.
