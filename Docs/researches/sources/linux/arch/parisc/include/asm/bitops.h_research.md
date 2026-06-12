# Research: sources/linux/arch/parisc/include/asm/bitops.h

## Purpose
Architecture header that defines PARISC bit-manipulation helpers with atomic and test-and-set style operations.

## Important APIs/Data Structures
Defined inline/local routines: `set_bit`, `clear_bit`, `change_bit`, `test_and_set_bit`, `test_and_clear_bit`, `test_and_change_bit`, `__ffs`, `ffs`, `fls`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_64BIT`.

## Dependencies
Direct include dependencies: `linux/compiler.h`, `asm/types.h`, `asm/byteorder.h`, `asm/barrier.h`, `linux/atomic.h`, `asm-generic/bitops/non-atomic.h`, `asm-generic/bitops/ffz.h`, `asm-generic/bitops/__fls.h`, `asm-generic/bitops/fls64.h`, `asm-generic/bitops/hweight.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_64BIT` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
