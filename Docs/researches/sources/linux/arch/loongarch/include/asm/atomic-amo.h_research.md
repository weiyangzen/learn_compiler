# Research: sources/linux/arch/loongarch/include/asm/atomic-amo.h

## Purpose
This header implements LoongArch atomic operations using AMO instructions. It provides the architecture’s fast atomic backend for CPUs that advertise hardware atomic memory operations.

## Important APIs/Data Structures
The core macro generators are `ATOMIC_OP`, `ATOMIC_OP_RETURN`, `ATOMIC_FETCH_OP`, and `ATOMIC_OPS`, which emit functions like `arch_atomic_add`, `arch_atomic_add_return`, `arch_atomic_fetch_add`, and their 64-bit variants. The file also defines many alias macros binding acquire/release/relaxed names onto the generated AMO-based implementations.

## Control Flow
Each generated inline function emits a single AMO instruction or small instruction sequence, optionally returning the previous or updated value. The control flow is minimal because the hardware AMO instruction provides the atomicity without software retry loops.

## Dependencies
It depends on `<linux/types.h>`, `<asm/barrier.h>`, and `<asm/cmpxchg.h>`. The file also assumes the CPU and toolchain support the specific `am*` instruction mnemonics used for 32-bit and 64-bit atomics.

## Integration Points
`atomic.h` includes this header when `CONFIG_CPU_HAS_AMO` is enabled, making it one branch of the architecture atomic API. Generic kernel synchronization primitives then consume the generated `arch_atomic_*` functions transparently.

## Risks
Atomic semantics are subtle: ordering aliases and return-value conventions must match the generic kernel memory model exactly. A wrong AMO mnemonic or missing barrier suffix would create concurrency bugs that are hard to reproduce.

## Test/Build Signals
The direct signal is successful compilation when `CONFIG_CPU_HAS_AMO=y`. Runtime validation requires concurrency-heavy tests that exercise add/sub/fetch and bitwise atomics under contention, including 64-bit variants on 64-bit builds.
