# Research: sources/linux/arch/parisc/include/asm/kfence.h

## Purpose
Supplies PARISC page and protection helpers for KFENCE guarded allocations.

## Important APIs/Data Structures
Defined inline/local routines: `arch_kfence_init_pool`, `kfence_protect_page`.

## Control Flow
Inline address/protection helpers map generic KFENCE expectations onto PARISC page-table semantics.

## Dependencies
Direct include dependencies: `linux/kfence.h`, `asm/pgtable.h`, `asm/tlbflush.h`.

## Integration Points
Used by the generic KFENCE allocator when enabled for PARISC.

## Risks
Wrong guard-page attributes would turn memory-safety checks into false negatives or spurious faults.

## Test/Build Signals
Signals are successful build with `CONFIG_KFENCE` and expected guard-page fault behavior in KFENCE self-tests.
