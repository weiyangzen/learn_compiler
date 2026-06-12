# Research: sources/linux/arch/hexagon/include/asm/bitops.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/bitops.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `_ASM_BITOPS_H`.

## Important APIs/Data Structures
Primary callable surface: `test_and_clear_bit`, `test_and_set_bit`, `test_and_change_bit`, `clear_bit`, `set_bit`, `change_bit`, `arch___clear_bit`, `arch___set_bit`, `arch___change_bit`, and `arch___test_and_clear_bit`. Important constants/macros: `_ASM_BITOPS_H`. Direct dependencies exposed in the file include `linux/compiler.h`, `asm/byteorder.h`, `asm/atomic.h`, `asm/barrier.h`, `asm-generic/bitops/lock.h`, `asm-generic/bitops/non-instrumented-non-atomic.h`, `asm-generic/bitops/fls64.h`, `asm-generic/bitops/sched.h`, `asm-generic/bitops/hweight.h`, and `asm-generic/bitops/le.h`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Header-level dependencies: `linux/compiler.h`, `asm/byteorder.h`, `asm/atomic.h`, `asm/barrier.h`, `asm-generic/bitops/lock.h`, `asm-generic/bitops/non-instrumented-non-atomic.h`, `asm-generic/bitops/fls64.h`, `asm-generic/bitops/sched.h`, `asm-generic/bitops/hweight.h`, `asm-generic/bitops/le.h`, and `asm-generic/bitops/ext2-atomic.h`.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `_ASM_BITOPS_H` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled.
