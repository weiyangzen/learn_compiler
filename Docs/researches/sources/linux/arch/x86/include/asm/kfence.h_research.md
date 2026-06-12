# Research: sources/linux/arch/x86/include/asm/kfence.h

## Purpose
Implements the x86 KFENCE page-protection helpers and 4 KiB pool-normalization logic.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_KFENCE_H`

## Control Flow
Initialization walks the KFENCE pool and splits large mappings to 4 KiB pages if needed; protect/unprotect flips the PTE present bit and, when protecting, flushes the local CPU TLB entry as a best-effort guard transition.

## Dependencies
- Direct includes: `<linux/bug.h>`, `<linux/kfence.h>`, `<asm/pgalloc.h>`, `<asm/pgtable.h>`, `<asm/set_memory.h>`, `<asm/tlbflush.h>`.
- Build signal from the file itself: approximately 93 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by generic KFENCE code to ensure the KFENCE pool is mapped with 4 KiB pages and to toggle PTE presence for guarded pages on x86.

## Risks
This code patches live kernel page tables and intentionally avoids global TLB shootdowns in some cases. Bugs can produce false positives, missed faults, or stale mappings.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
