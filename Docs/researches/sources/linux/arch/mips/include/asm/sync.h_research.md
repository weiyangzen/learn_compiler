# Research: sources/linux/arch/mips/include/asm/sync.h

## Purpose
Defines symbolic encodings for MIPS `sync` instruction variants and wraps them in portable assembler macros. It lets assembly users request the strongest available ordering semantics without hand-coding ISA differences.

## Important APIs/Data Structures
Prominent macros/constants: `__MIPS_ASM_SYNC_H__`, `__SYNC_none`, `__SYNC_full`, `__SYNC_aq`, `__SYNC_rl`, `__SYNC_mb`, `__SYNC_ginv`, `__SYNC_always`, `__SYNC`, `__SYNC_ELSE`.

## Control Flow
Pure compile-time control. The `__SYNC_*` constants and wrapper macros select which immediate values are emitted based on assembler support and target ISA capabilities.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Consumed by MIPS assembly that needs explicit memory-ordering barriers, especially low-level locking and atomic paths.

## Risks
Ordering bugs are architecture-wide and extremely subtle. If the chosen encoding does not match the target ISA or intended barrier strength, failures show up as rare concurrency corruption.

## Test/Build Signals
Build behavior depends on `CONFIG_CPU_CAVIUM_OCTEON`, `CONFIG_WEAK_ORDERING`, `CONFIG_WEAK_REORDERING_BEYOND_LLSC`, `CONFIG_CPU_LOONGSON3_WORKAROUNDS`, `CONFIG_CPU_HAS_SYNC`. The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
