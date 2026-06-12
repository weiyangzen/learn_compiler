# Research: sources/linux/arch/xtensa/include/asm/cmpxchg.h

## Purpose
Implements Xtensa compare-exchange and exchange primitives on top of architecture atomic mechanisms.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `__cmpxchg_called_with_bad_pointer`, `cmpxchg_emu_u8`, `__cmpxchg_u32`, `__typeof__`, `sizeof`, `__generic_cmpxchg_local`, `READ_ONCE`, `while`.
- Important macros/constants include `_XTENSA_CMPXCHG_H`, `arch_cmpxchg`, `arch_cmpxchg_local`, `arch_cmpxchg64_local`, `arch_cmpxchg64`, `arch_xchg`.

## Control Flow
- Control flow is label-driven in assembly, with notable handoff points such as `default`.
- The implementation also relies on macro-style helpers such as `READ_ONCE`, which indicates interaction with common low-level infrastructure.
- There is at least one `switch`-based dispatch path, so runtime behavior branches on CPU family, operation class, or configuration state.

## Dependencies
- Direct header dependencies: `linux/bits.h`, `linux/stringify.h`, `linux/cmpxchg-emu.h`, `asm-generic/cmpxchg-local.h`.

## Integration Points
- Concrete entry points or labels in this file form the runtime handoff surface for neighboring architecture code.

## Risks
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/bits.h`, `linux/stringify.h`, `linux/cmpxchg-emu.h`, `asm-generic/cmpxchg-local.h`.
- Assembler coverage is tied to the build targets that include this file; labels such as `default` must assemble and link correctly.
- Compile-time behavior is steered by local macros such as `_XTENSA_CMPXCHG_H`, `arch_cmpxchg`, `arch_cmpxchg_local`, `arch_cmpxchg64_local`, `arch_cmpxchg64`.
