# Research: sources/linux/arch/loongarch/include/asm/atomic.h

## Purpose
This header is the top-level LoongArch atomic API. It selects the correct backend for the current CPU capability, defines register-width-specific instruction mnemonics, and provides additional higher-level atomic helpers not fully covered by the backend-specific headers.

## Important APIs/Data Structures
Important pieces include backend selection via `#ifdef CONFIG_CPU_HAS_AMO`, the width-dependent instruction macros `__LL`, `__SC`, `__AMADD`, `__AMOR`, `__AMAND_DB`, `__AMOR_DB`, and `__AMXOR_DB`, plus helper functions `arch_atomic_fetch_add_unless()`, `arch_atomic_sub_if_positive()`, `arch_atomic64_fetch_add_unless()`, and `arch_atomic64_sub_if_positive()`. It also defines `ATOMIC_INIT`, `arch_atomic_read`, and `arch_atomic_set`.

## Control Flow
Preprocessor control chooses either `atomic-amo.h` or `atomic-llsc.h`, then the local helper functions implement CAS-like retry loops for conditional update operations such as add-unless and sub-if-positive. Those helpers contain explicit LL/SC loops and negative-result checks where necessary.

## Dependencies
It depends on generic types and barrier/cmpxchg headers plus one of the backend atomic headers and possibly `asm-generic/atomic64.h` when `CONFIG_GENERIC_ATOMIC64` is set. The instruction mnemonic definitions depend on whether `long` is 32 or 64 bits.

## Integration Points
This header is the architecture-facing implementation of the generic atomic API used throughout the kernel on LoongArch. It unifies backend-specific low-level atomics with extra helpers needed by generic lock-free code.

## Risks
Any mismatch between the selected backend, the width-dependent mnemonics, and the higher-level helper loops can create subtle concurrency failures. Because the file mixes backend selection with custom helpers, it is easy for one path to drift from the memory-model guarantees of the others.

## Test/Build Signals
Compile coverage is broad because atomic operations are used throughout the kernel. Runtime validation should include both AMO and LL/SC configurations and stress conditional helpers like add-unless and sub-if-positive under contention.
