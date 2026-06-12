# Research: sources/linux/arch/arm64/kernel/vdso/vgetrandom.c

## Purpose
- Provides the arm64 vDSO entry point for `getrandom`.
- Selects between a userspace fast path and a syscall fallback.

## Important APIs/Data Structures
- `__kernel_getrandom(void *buffer, size_t len, unsigned int flags, void *opaque_state, size_t opaque_len)` is the exported symbol.
- Uses `__cvdso_getrandom` for the common fast path and `getrandom_syscall` as the fallback.

## Control Flow
- If `ARM64_HAS_FPSIMD` is available, directly calls the common vDSO implementation.
- Otherwise, recognizes a probe-style sentinel call `(opaque_len == ~0UL && !buffer && !len && !flags)` and returns `-ENOSYS`.
- All other no-FPSIMD cases fall back to the real syscall.

## Dependencies
- Depends on common vDSO getrandom helpers and arm64 alternative-capability checks.

## Integration Points
- Exported from the vDSO linker script as `__kernel_getrandom`.
- Couples the generic common vDSO getrandom logic with an arm64-specific hardware capability gate.

## Risks
- The sentinel `-ENOSYS` probe behavior is ABI-visible and easy to break accidentally if the fallback logic is simplified.
- Fast-path eligibility depends on FPSIMD availability because the arm64 ChaCha backend is SIMD-based.

## Test/Build Signals
- Extremely small wrapper; most behavior is integration policy rather than local algorithmic complexity.
- Presence in the Makefile and linker script confirms it is part of the stable vDSO surface.
