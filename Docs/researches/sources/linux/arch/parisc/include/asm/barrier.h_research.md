# Research: sources/linux/arch/parisc/include/asm/barrier.h

## Purpose
Architecture header that defines PARISC memory-ordering barriers and SMP-aware synchronization primitives.

## Important APIs/Data Structures
Primary exported declarations: `typeof`, `compiletime_assert_atomic_type`. Important macros/constants: `synchronize_caches`, `mb`, `rmb`, `wmb`, `dma_rmb`, `dma_wmb`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `__ASSEMBLER__`, `CONFIG_SMP`, `CONFIG_64BIT`.

## Dependencies
Direct include dependencies: `asm/alternative.h`, `asm-generic/barrier.h`. Behavior/layout depends on config guards such as `__ASSEMBLER__`, `CONFIG_SMP`, `CONFIG_64BIT`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `__ASSEMBLER__`, `CONFIG_SMP`, `CONFIG_64BIT` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
