# Research: sources/linux/arch/xtensa/include/asm/futex.h

## Purpose
Implements Xtensa futex atomic operations and compare logic used by the generic futex core.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `futex_atomic_op_inuser_local`, `futex_atomic_cmpxchg_inatomic_local`.
- Important macros/constants include `_ASM_XTENSA_FUTEX_H`, `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`, `__futex_atomic_op`.

## Control Flow
- Control flow is label-driven in assembly, with notable handoff points such as `default`.
- There is at least one `switch`-based dispatch path, so runtime behavior branches on CPU family, operation class, or configuration state.

## Dependencies
- Direct header dependencies: `linux/futex.h`, `linux/uaccess.h`, `linux/errno.h`, `asm-generic/futex.h`.

## Integration Points
- Concrete entry points or labels in this file form the runtime handoff surface for neighboring architecture code.

## Risks
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/futex.h`, `linux/uaccess.h`, `linux/errno.h`, `asm-generic/futex.h`.
- Assembler coverage is tied to the build targets that include this file; labels such as `default` must assemble and link correctly.
- Compile-time behavior is steered by local macros such as `_ASM_XTENSA_FUTEX_H`, `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`, `__futex_atomic_op`.
