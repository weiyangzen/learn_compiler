# Research: sources/linux/arch/openrisc/include/asm/atomic.h

## Purpose
This header provides atomic arithmetic and fetch-update primitives for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `ATOMIC_OP_RETURN`.
- Important macros and constants include `__ASM_OPENRISC_ATOMIC_H`, `ATOMIC_OP`, `ATOMIC_OP_RETURN`, `ATOMIC_FETCH_OP`, `arch_atomic_add_return`, `arch_atomic_sub_return`.
- The file is built around dependencies from `<linux/types.h>`, `<asm/cmpxchg.h>`.

## Control Flow
- The source is organized around `ATOMIC_OP_RETURN`, which appear in the order callers or boot paths consume them.
- The hot path uses load-linked/store-conditional retry loops, so failed reservations spin until the update commits.

## Dependencies
- Direct include dependencies are `<linux/types.h>`, `<asm/cmpxchg.h>`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.
- It contributes low-level ABI or primitive contracts that other OpenRISC sources compile against once the architecture is enabled in `sources/linux/arch/openrisc/Kconfig`.

## Risks
- These low-level primitives are widely reused, so off-by-one logic, overlap mistakes, or missing barriers can propagate corruption far from the original call site.
- Atomic retry loops rely on correct reservation semantics and memory clobbers; subtle ordering bugs may only reproduce under SMP or contention.

## Test/Build Signals
- Link-time visibility of routines like `ATOMIC_OP_RETURN` is a direct build signal for this file.
- Architecture selftests or generic kernel paths that stress copies, atomic updates, or delay loops are the most relevant functional checks.
