# Research: sources/linux/arch/s390/kernel/vdso/vgetrandom.c

## Purpose
- Bridges the generic vDSO getrandom implementation onto s390, selecting the in-vDSO fast path only when the required facility is available and falling back to the syscall otherwise.

## Important APIs and Data Structures
- `__kernel_getrandom(void *buffer, size_t len, unsigned int flags, void *opaque_state, size_t opaque_len)`: user-visible vDSO getrandom entry implementation.
- Uses `test_facility(129)` to decide whether to call `__cvdso_getrandom(...)`.

## Control Flow
- If facility 129 is present, the function delegates to the generic vDSO getrandom implementation.
- Otherwise it handles the feature-probe sentinel call by returning `-ENOSYS` for the special opaque-argument combination, and for normal requests falls back to `getrandom_syscall(...)`.

## Dependencies
- Generic vDSO getrandom code and s390 facility detection helpers.

## Integration Points
- Exported through the vDSO wrapper/linker machinery as `__kernel_getrandom`.
- Cooperates with libc feature probing using the documented `opaque_len == ~0UL` sentinel convention.

## Risks
- Incorrect facility gating would either skip the fast path on capable hardware or attempt unsupported instructions in user context.
- The sentinel probe behavior must remain compatible with libc expectations.

## Test/Build Signals
- Runtime signals include successful vDSO getrandom acceleration on capable machines and clean syscall fallback or `-ENOSYS` probing otherwise.
