# Research: sources/linux/arch/arm/mm/proc-macros.S

## Purpose
Centralizes shared ARM MM assembly macros for context-ID extraction, cache-line sizing, PTE translation, processor-function table generation, and protection-region encoding.

## Important APIs/Data Structures
- Accessor macros: `vma_vm_mm`, `vma_vm_flags`, `act_mm`, `mmid`, `asid`.
- Control/register helpers: `crval`, `dcache_line_size`, `icache_line_size`.
- PTE encoders: `armv6_mt_table`, `armv6_set_pte_ext`, `armv3_set_pte_ext`, `xscale_set_pte_ext_*`.
- Table generator `define_processor_functions`.
- Protection-region helpers `pr_sz` and `pr_val`.

## Control Flow
- The file is purely macro-driven: processor-specific assembly sources expand these helpers into real entry points and tables.
- `armv6_set_pte_ext` and `armv3_set_pte_ext` translate Linux PTE bits into hardware format, then clean/flush the hardware copy.
- `define_processor_functions` emits the canonical `struct processor`-like function table in assembly, optionally filling suspend hooks and omitting `set_pte` for noMMU targets.
- `pr_sz/pr_val` compute MPU/protection-area size encodings used by noMMU processor setup files.

## Dependencies
- Layout constants from `<asm/asm-offsets.h>`, `<asm/pgtable.h>`, and `<asm/thread_info.h>`.
- Heavy dependence on ARM PTE bit layout and compile-time assertions checking those assumptions.

## Integration Points
- Included by nearly every processor-specific assembly file in this directory.
- Encodes the ABI between low-level processor support files and the generic processor-selection code in `asm/proc-fns.h`.

## Risks
- This file is a single point of failure: a bad macro expansion affects many CPUs at once.
- The PTE translation macros rely on exact bit layouts; if ARM PTE definitions change, these macros can silently generate wrong hardware entries.

## Test/Build Signals
- Contains compile-time sanity checks for PTE bit relationships, which are the main explicit build guard.
- Runtime signals span the whole ARM MM subsystem because many processor files expand these macros directly.
