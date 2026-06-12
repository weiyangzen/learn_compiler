# Research: sources/libunwind/include/tdep-ia64/rse.h

## Purpose
Provides inline helper math for IA-64's Register Stack Engine (RSE), which is essential for translating between backing-store addresses, RNAT slots, and logical register counts.

## Important APIs/Data Structures
- `rse_slot_num(uint64_t addr)` computes the slot number within an RSE block.
- `rse_is_rnat_slot(uint64_t addr)` checks whether an address refers to an RNAT slot.
- `rse_rnat_addr(uint64_t slot_addr)` returns the RNAT slot covering a given register slot.
- `rse_num_regs(uint64_t bspstore, uint64_t bsp)` computes logical register count between two pointers while accounting for RNAT slots.
- `rse_skip_regs(uint64_t addr, long num_regs)` advances or rewinds a backing-store address by a logical register count.

## Control Flow
All logic is inline arithmetic. Callers use these helpers while walking the register backing store or reasoning about dirty partitions.

## Dependencies
- Includes `<libunwind.h>` for shared integer and unwind-related types.

## Integration Points
- Used by IA-64-specific unwind code that must map from architectural BSP/BSPSTORE values to actual memory layout.
- Complements the larger IA-64 cursor and register-stack tracking defined in `tdep-ia64/libunwind_i.h`.

## Risks
- Off-by-one mistakes in RSE math are catastrophic because they shift all subsequent preserved-register reconstruction.
- The helpers assume canonical IA-64 slot sizing and RNAT frequency.

## Test/Build Signals
- Build signal: inline helpers compile in both application and libunwind contexts.
- Runtime signal: computed RNAT addresses and register counts match hardware behavior in IA-64 unwind tests.
