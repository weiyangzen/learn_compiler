# Research: sources/linux/arch/xtensa/include/asm/bitops.h

## Purpose
Implements Xtensa bit manipulation primitives and their atomic/non-atomic variants.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `asm`, `__cntlz`.
- Important macros/constants include `_XTENSA_BITOPS_H`, `BIT_OP`, `TEST_AND_BIT_OP`, `BIT_OPS`.

## Control Flow
- Control flow is build-system driven rather than runtime-driven; make/Kbuild evaluates the assignments and targets in file order to decide artifacts and sub-build participation.
- The implementation also relies on macro-style helpers such as `BIT_OP`, `TEST_AND_BIT_OP`, `BIT_OPS`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `asm/processor.h`, `asm/byteorder.h`, `asm/barrier.h`, `asm-generic/bitops/non-atomic.h`, `asm-generic/bitops/ffs.h`, `asm-generic/bitops/__ffs.h`, `asm-generic/bitops/ffz.h`, `asm-generic/bitops/fls.h`, `asm-generic/bitops/__fls.h`, `asm-generic/bitops/fls64.h`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `asm/processor.h`, `asm/byteorder.h`, `asm/barrier.h`, `asm-generic/bitops/non-atomic.h`, `asm-generic/bitops/ffs.h`, `asm-generic/bitops/__ffs.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_BITOPS_H`, `BIT_OP`, `TEST_AND_BIT_OP`, `BIT_OPS`.
