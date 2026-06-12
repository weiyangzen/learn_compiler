# Research: sources/linux/arch/x86/entry/vdso/vdso64/vgetrandom.c

## Purpose
Provides the x86-64 vDSO wrapper for `getrandom`, forwarding to the shared generic vDSO getrandom implementation.

## Important APIs/Data Structures
Exports `__vdso_getrandom` and a weak alias `getrandom`. The actual logic is included from `lib/vdso/getrandom.c`, while this wrapper just passes the five arguments through unchanged.

## Control Flow
`__vdso_getrandom` is a one-line forwarder to `__cvdso_getrandom`. There is no local fallback or policy logic in this file.

## Dependencies
Depends on the included generic vDSO getrandom implementation and on the architecture-specific ChaCha helper in `vgetrandom-chacha.S` that the shared code can call.

## Integration Points
This file is the exported ABI front-end for the x86 vDSO random fast path. Its symbol export is controlled by `vdso64.lds.S`.

## Risks
The wrapper itself is low risk, but the ABI must stay in sync with the shared generic implementation’s opaque-state contract and with the availability of the architecture-specific ChaCha helper.

## Test/Build Signals
Build signals are successful inclusion of `lib/vdso/getrandom.c` and linkage against `__arch_chacha20_blocks_nostack`. Runtime signals are that user-space `getrandom` can complete through the vDSO without a syscall when the shared implementation permits it.
