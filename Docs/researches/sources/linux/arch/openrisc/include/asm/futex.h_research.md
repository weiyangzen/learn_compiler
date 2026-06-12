# Research: sources/linux/arch/openrisc/include/asm/futex.h

## Purpose
This header provides futex atomic-operation support for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Primary callable routines include `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`.
- Important macros and constants include `__ASM_OPENRISC_FUTEX_H`, `__futex_atomic_op`.
- The file is built around dependencies from `<linux/futex.h>`, `<linux/uaccess.h>`, `<asm/errno.h>`.

## Control Flow
- The source is organized around `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`, which appear in the order callers or boot paths consume them.
- Control flow includes switch-based decoding of architecture causes, flags, or operation selectors.
- The hot path uses load-linked/store-conditional retry loops, so failed reservations spin until the update commits.

## Dependencies
- Direct include dependencies are `<linux/futex.h>`, `<linux/uaccess.h>`, `<asm/errno.h>`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.
- It contributes low-level ABI or primitive contracts that other OpenRISC sources compile against once the architecture is enabled in `sources/linux/arch/openrisc/Kconfig`.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Atomic retry loops rely on correct reservation semantics and memory clobbers; subtle ordering bugs may only reproduce under SMP or contention.

## Test/Build Signals
- Link-time visibility of routines like `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
