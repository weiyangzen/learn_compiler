# Research: sources/linux/tools/include/asm/atomic.h

## Purpose
Selects the appropriate atomic implementation for tools builds.

## Important APIs/data structures
Re-exports architecture `atomic_t` and atomic operation APIs from x86 or generic GCC atomics.

## Control flow
The preprocessor includes x86 atomic definitions on `__i386__` or `__x86_64__`; all other targets use `asm-generic/atomic-gcc.h`.

## Dependencies
Depends on architecture headers under `tools/arch/...` or the generic atomic header.

## Integration points
Included by `linux/atomic.h`, which adds higher-level helpers such as `atomic_try_cmpxchg`.

## Risks
Target macro detection controls semantics. Non-x86 builds get generic GCC atomics, which may differ from kernel architecture atomics in ordering details.

## Test/build signals
Compile atomic users on x86 and at least one generic target; run smoke tests around compare-exchange and increment helpers.
