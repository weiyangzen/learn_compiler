# Research: sources/linux/arch/loongarch/vdso/vgetrandom.c

## Purpose
This file exports the LoongArch vDSO `getrandom` entry point and forwards it to the generic common-vDSO implementation.

## Important APIs/data structures
- `__vdso_getrandom(void *buffer, size_t len, unsigned int flags, void *opaque_state, size_t opaque_len)`.
- `__cvdso_getrandom(...)`.

## Control flow
- The function is a thin wrapper that forwards all arguments to `__cvdso_getrandom()` and returns its result.

## Dependencies
- Generic common-vDSO getrandom implementation and Linux integer types.

## Integration points
- Exported through the vDSO linker script as the userspace `getrandom` fast path.
- Relies on architecture-specific ChaCha support in `vgetrandom-chacha.S` plus generic vDSO getrandom logic.

## Risks
- Minimal wrapper; correctness depends on ABI compatibility with the generic common-vDSO implementation.

## Test/build signals
- Runtime signal: userspace `getrandom` through the vDSO should match syscall semantics.
