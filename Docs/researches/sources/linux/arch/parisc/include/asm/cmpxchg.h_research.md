# Research: sources/linux/arch/parisc/include/asm/cmpxchg.h

## Purpose
Architecture header that defines PARISC compare-exchange and exchange primitives used by lock-free code.

## Important APIs/Data Structures
Defined inline/local routines: `__arch_xchg`, `__cmpxchg`. Important macros/constants: `arch_xchg`, `arch_cmpxchg`, `arch_cmpxchg_local`, `arch_cmpxchg64_local`, `arch_cmpxchg64`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_64BIT`.

## Dependencies
Direct include dependencies: `asm-generic/cmpxchg-local.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_64BIT` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
