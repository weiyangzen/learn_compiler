# Research: sources/linux/arch/parisc/include/asm/prefetch.h

## Purpose
Architecture header that defines PARISC software prefetch helpers emitted as PARISC load sequences.

## Important APIs/Data Structures
Defined inline/local routines: `prefetch`, `prefetchw`. Important macros/constants: `ARCH_HAS_PREFETCH`, `ARCH_HAS_PREFETCHW`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `__ASSEMBLER__`, `CONFIG_PREFETCH`, `CONFIG_PA20`.

## Dependencies
Behavior/layout depends on config guards such as `__ASSEMBLER__`, `CONFIG_PREFETCH`, `CONFIG_PA20`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `__ASSEMBLER__`, `CONFIG_PREFETCH`, `CONFIG_PA20` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
