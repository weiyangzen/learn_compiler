# Research: sources/linux/arch/openrisc/include/asm/cmpxchg.h

## Purpose
This header provides compare-exchange and exchange primitives for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `cmpxchg_u32`, `xchg_u32`, `cmpxchg_small`, `xchg_small`, `__cmpxchg`, `__arch_xchg`.
- Important macros and constants include `__ASM_OPENRISC_CMPXCHG_H`, `__HAVE_ARCH_CMPXCHG`, `arch_cmpxchg`, `arch_xchg`.
- The file is built around dependencies from `<linux/bits.h>`, `<linux/compiler.h>`, `<linux/types.h>`.

## Control Flow
- The source is organized around `cmpxchg_u32`, `xchg_u32`, `cmpxchg_small`, `xchg_small`, `__cmpxchg`, `__arch_xchg`, which appear in the order callers or boot paths consume them.
- Control flow includes switch-based decoding of architecture causes, flags, or operation selectors.
- The hot path uses load-linked/store-conditional retry loops, so failed reservations spin until the update commits.

## Dependencies
- Direct include dependencies are `<linux/bits.h>`, `<linux/compiler.h>`, `<linux/types.h>`.
- Cross-file linkage is visible through declarations such as `__cmpxchg_called_with_bad_pointer`, `__xchg_called_with_bad_pointer`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.
- It contributes low-level ABI or primitive contracts that other OpenRISC sources compile against once the architecture is enabled in `sources/linux/arch/openrisc/Kconfig`.

## Risks
- These low-level primitives are widely reused, so off-by-one logic, overlap mistakes, or missing barriers can propagate corruption far from the original call site.
- Atomic retry loops rely on correct reservation semantics and memory clobbers; subtle ordering bugs may only reproduce under SMP or contention.

## Test/Build Signals
- Link-time visibility of routines like `cmpxchg_u32`, `xchg_u32`, `cmpxchg_small`, `xchg_small`, `__cmpxchg`, `__arch_xchg` is a direct build signal for this file.
- Architecture selftests or generic kernel paths that stress copies, atomic updates, or delay loops are the most relevant functional checks.
