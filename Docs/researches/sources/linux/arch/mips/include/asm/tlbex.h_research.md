# Research: sources/linux/arch/mips/include/asm/tlbex.h

## Purpose
Declares the programmatic builder interface for MIPS TLB exception handlers generated with UASM. It separates handler construction, relocation bookkeeping, and the final installed handler entry symbols.

## Important APIs/Data Structures
Callable surface: `build_get_pmde64`, `build_get_pgde32`, `build_get_ptep`, `build_update_entries`, `build_tlb_write_entry`, `build_tlb_refill_handler`, `handle_tlbl`, `handle_tlbs`, `handle_tlbm`. Key structs: `struct uasm_label`, `struct uasm_reloc`. Key enums: `enum tlb_write_entry`.

## Control Flow
Runtime exception control flow is generated elsewhere, but this header exposes the construction stages: page-directory lookup builders, entry update builders, write-mode selection via `enum tlb_write_entry`, and final refill handler assembly.

## Dependencies
Direct dependencies: `asm/uasm.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Tied directly to `uasm.h`, MMU bring-up, and the low-level TLB refill/load/store/miss handlers whose start/end symbols are exported here.

## Risks
Very high. Generated handlers must match the active page-table format and CPU hazard rules exactly; otherwise TLB misses recurse or corrupt translation state.

## Test/Build Signals
Extern or inline entry points exposed here include `build_get_pmde64`, `build_get_pgde32`, `build_get_ptep`, `build_update_entries`, `build_tlb_write_entry`, `build_tlb_refill_handler`, `handle_tlbl`, `handle_tlbs`.
