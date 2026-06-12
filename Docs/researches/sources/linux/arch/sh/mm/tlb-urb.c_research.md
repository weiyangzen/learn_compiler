# Research: sources/linux/arch/sh/mm/tlb-urb.c

## Purpose
- Manages SH wired TLB/URB entries, letting temporary mappings reserve hardware slots and later release them safely.

## Important APIs/Data Structures
- Important APIs are `tlb_wire_entry()` and `tlb_unwire_entry()`, which coordinate with the global URB count and normal TLB update helpers.
- Locally defined functions include Copyright, tlb_unwire_entry.

## Control Flow
- Wiring decrements the available URB slot count, programs the mapping through `__update_tlb()`, and leaves it resident; unwiring reverses the accounting and invariants when the special mapping is no longer needed.

## Dependencies
- Includes architecture and kernel interfaces: linux/mm.h, linux/io.h, asm/tlb.h, asm/mmu_context.h.
- Depends on SH MMU control register semantics, `__update_tlb()`, and callers such as early/fixed mapping setup.

## Integration Points
- Used by boot-time or special mapping code that must pin translations in hardware.

## Risks
- The `BUG_ON` accounting makes misuse obvious, but wrong URB bookkeeping can still poison later TLB management globally.

## Test/Build Signals
- File size is 93 lines, which is a rough signal of maintenance complexity and review surface.
- Validation needs wire/unwire lifecycle coverage and stress around the hardware entry limit.
