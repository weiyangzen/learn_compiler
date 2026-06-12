# Research: sources/linux/arch/nios2/include/asm/pgtable-bits.h

## Purpose
This header provides page-table bit encodings and protection-flag definitions for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Important macros and constants include `_ASM_NIOS2_PGTABLE_BITS_H`, `_PAGE_GLOBAL`, `_PAGE_EXEC`, `_PAGE_WRITE`, `_PAGE_READ`, `_PAGE_CACHED`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- This file has minimal explicit dependencies and instead relies on the generic kernel interfaces that include or invoke it.

## Integration Points
- It is consumed by the Nios II MM implementation in `sources/linux/arch/nios2/mm/`, especially fault, TLB, pgtable, and context-management code.

## Risks
- This file influences page tables, TLB state, fault handling, or user-memory access, so mistakes can cause hard-to-debug crashes, silent corruption, or security boundary failures.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `_ASM_NIOS2_PGTABLE_BITS_H`, `_PAGE_GLOBAL`, `_PAGE_EXEC`, `_PAGE_WRITE`, `_PAGE_READ`, `_PAGE_CACHED` without needing fallback generic definitions.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
